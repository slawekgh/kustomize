# Kustomize — co to jest, do czego służy i jak działa

## Spis treści

1. [Problem, który Kustomize rozwiązuje](#1-problem-który-kustomize-rozwiązuje)
2. [Czym jest Kustomize](#2-czym-jest-kustomize)
3. [Struktura projektu: base i overlays](#3-struktura-projektu-base-i-overlays)
4. [Plik kustomization.yaml](#4-plik-kustomizationyaml)
5. [Jak działa — przepływ pracy](#5-jak-działa--przepływ-pracy)
6. [Mechanizm patches — JSON patches](#6-mechanizm-patches--json-patches)
7. [Transformer nameSuffix i namePrefix](#7-transformer-namesuffix-i-nameprefix)
8. [Dwa podejścia do overlayów — dev vs prod w tym repo](#8-dwa-podejścia-do-overlayów--dev-vs-prod-w-tym-repo)
9. [ArgoCD + Kustomize — jak to się spina](#9-argocd--kustomize--jak-to-się-spina)
10. [Sync-waves — kolejność wdrożeń](#10-sync-waves--kolejność-wdrożeń)
11. [Co żyje na klastrze](#11-co-żyje-na-klastrze)
12. [Podsumowanie i dobre praktyki](#12-podsumowanie-i-dobre-praktyki)

---

## 1. Problem, który Kustomize rozwiązuje

Wyobraź sobie, że masz aplikację działającą w środowisku **dev** i **prod**. Obydwa środowiska potrzebują tych samych obiektów Kubernetes (Deployment, ConfigMap, Namespace), ale różnią się detalami:

| Cecha               | dev            | prod            |
|---------------------|----------------|-----------------|
| Liczba replik       | 1              | 4               |
| Nazwa namespace     | namespace-dev  | namespace-prod  |
| Nazwa deploymentu   | *-dev          | deployment-prod |

**Bez Kustomize** masz dwa wyjścia, oba złe:

- **Kopiujesz pliki YAML** dla każdego środowiska → duplikacja, każda zmiana wymaga edycji w wielu miejscach.
- **Piszesz szablony (np. Helm)** → ogromna złożoność, templating language w YAML, trudne debugowanie.

**Kustomize** rozwiązuje to elegancko: masz **jedną bazę** (wspólne YAML-e) i **overlaye** (tylko to, co się różni). Zero duplikacji, zero szablonów.

---

## 2. Czym jest Kustomize

Kustomize to narzędzie do **zarządzania konfiguracją Kubernetes** oparte na nakładkach (overlays). Działa na czystych plikach YAML — nie wymaga żadnego języka szablonów.

**Kluczowe cechy:**

- Wbudowany w `kubectl` — dostępny przez `kubectl kustomize` lub `kubectl apply -k`
- Dostępny też jako osobne narzędzie: `kustomize build`
- Operuje na czystych YAML-ach, nie modyfikuje oryginałów
- Generuje finalny YAML w locie, który trafia do klastra

**Jak uruchomić:**

```bash
# Podgląd co wygeneruje (nic nie aplikuje)
kubectl kustomize ./overlays/dev
kubectl kustomize ./overlays/prod

# Aplikuj bezpośrednio na klaster
kubectl apply -k ./overlays/dev
kubectl apply -k ./overlays/prod
```

---

## 3. Struktura projektu: base i overlays

To repo ma klasyczną strukturę Kustomize:

```
argo-kustomize-2026/
├── base/                          # wspólna baza — zasoby "generyczne"
│   ├── kustomization.yaml         # lista zasobów w bazie
│   ├── namespace.yaml
│   ├── deployment.yaml
│   └── configmap.yaml
│
└── overlays/                      # nakładki na bazę — per środowisko
    ├── dev/
    │   └── kustomization.yaml     # co zmienić względem bazy dla dev
    └── prod/
        └── kustomization.yaml     # co zmienić względem bazy dla prod
```

### base — punkt wyjścia

Baza zawiera zasoby z **generycznymi, neutralnymi nazwami**. Nie wdraża się jej bezpośrednio — służy wyłącznie jako fundament dla overlayów.

```yaml
# base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - namespace.yaml
  - configmap.yaml
  - deployment.yaml
```

```yaml
# base/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: namespace-generic          # neutralna, "placeholder" nazwa
  labels:
    alamakota: dwa
    alamapsa: dwa
```

```yaml
# base/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deployment-generic         # neutralna nazwa
  namespace: namespace-generic
spec:
  replicas: 2                      # domyślna liczba replik
  ...
```

```yaml
# base/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: config-map-generic         # neutralna nazwa
  namespace: namespace-generic
data:
  raz: "3"
  dwa: "DANE Z KLUCZA dwa Z CM"
```

### overlays — tu dzieje się magia

Overlay **nie kopiuje** pliku base. Wskazuje na bazę i deklaruje tylko **zmiany**:

```yaml
resources:
  - ../../base     # wskazanie na bazę
```

---

## 4. Plik kustomization.yaml

To serce Kustomize. Każdy katalog z zasobami musi mieć `kustomization.yaml`.

**Najważniejsze pola:**

| Pole            | Co robi                                                    |
|-----------------|------------------------------------------------------------|
| `resources`     | Lista plików YAML lub katalogów do włączenia               |
| `patches`       | Lista zmian (JSON patch lub strategic merge patch)         |
| `nameSuffix`    | Dodaje suffix do nazw wszystkich zasobów (z wyjątkami)     |
| `namePrefix`    | Dodaje prefix do nazw wszystkich zasobów                   |
| `namespace`     | Ustawia namespace dla wszystkich zasobów                   |
| `commonLabels`  | Dodaje etykiety do wszystkich zasobów                      |
| `images`        | Podmienia obrazy kontenerów                                |

---

## 5. Jak działa — przepływ pracy

Kustomize działa w potoku transformacji:

```
base YAML-e
     │
     ▼
[wczytanie zasobów z base/]
     │
     ▼
[aplikowanie patches]        ← tu działają JSON patches z overlaya
     │
     ▼
[aplikowanie transformerów]  ← tu działa nameSuffix, namePrefix, itp.
     │
     ▼
finalny YAML → kubectl apply
```

**Ważna kolejność:** patches działają **przed** transformerami (nameSuffix/namePrefix). Ma to kluczowe znaczenie — szczegóły w rozdziale 7.

---

## 6. Mechanizm patches — JSON patches

Kustomize obsługuje dwa rodzaje łatek. W tym repo używamy **JSON patches** (RFC 6902).

### Składnia JSON patch

```yaml
patches:
  - patch: |-
      - op: replace           # operacja: replace, add, remove
        path: /metadata/name  # ścieżka JSON do pola (/ = separator)
        value: nowa-wartosc   # nowa wartość
    target:
      kind: Deployment        # do jakiego rodzaju zasobu
      name: deployment-generic # do zasobu o tej nazwie (oryginalnej z bazy!)
```

**Dostępne operacje:**

| Operacja  | Opis                              |
|-----------|-----------------------------------|
| `replace` | Podmień istniejącą wartość        |
| `add`     | Dodaj nowe pole                   |
| `remove`  | Usuń pole                         |

### Przykłady z tego repo

**Zmiana liczby replik (dev → 1 replika):**

```yaml
# overlays/dev/kustomization.yaml
- patch: |-
    - op: replace
      path: /spec/replicas
      value: 1
  target:
    kind: Deployment
    name: deployment-generic
```

**Zmiana namespace w Deploymencie:**

```yaml
- patch: |-
    - op: replace
      path: /metadata/namespace
      value: namespace-dev
  target:
    kind: Deployment
    name: deployment-generic
```

**Podmiana nazwy ConfigMap w volumenie Deploymentu:**

```yaml
- patch: |-
    - op: replace
      path: /spec/template/spec/volumes/0/configMap/name
      value: config-map-generic-dev
  target:
    kind: Deployment
    name: deployment-generic
```

Ścieżka `/spec/template/spec/volumes/0/configMap/name` — `0` to indeks pierwszego elementu tablicy `volumes`.

### Dlaczego ten ostatni patch jest konieczny?

W `base/deployment.yaml` volumen referencjonuje ConfigMap po nazwie:

```yaml
volumes:
- name: wolumen
  configMap:
    name: cmbasic    # ← ta nazwa jest "brudna" w bazie
```

Kustomize **nie śledzi automatycznie** referencji do ConfigMap wewnątrz spec Deploymentu. Transformer `nameSuffix` doda `-dev` do `metadata.name` ConfigMap, ale nie wie, że trzeba też zaktualizować tę referencję w volumenie. Dlatego robimy to ręcznie przez patch.

---

## 7. Transformer nameSuffix i namePrefix

`nameSuffix: -dev` w overlayowym `kustomization.yaml` automatycznie dodaje suffix `-dev` do `metadata.name` wszystkich zasobów.

### Co dostaje suffix, a co nie

**Ważna właściwość:** Kustomize **nie dodaje** nameSuffix/namePrefix do zasobów typu `Namespace`.

Dzieje się tak, bo zmiana nazwy Namespace byłaby ryzykowna — inne zasoby referencjonują namespace przez `metadata.namespace` i Kustomize nie śledzi tych zależności automatycznie dla tego pola.

**Wynik dla dev overlaya:**

```
base name              → po nameSuffix: -dev
─────────────────────────────────────────────
namespace-generic      → namespace-generic   (Namespace — bez zmian!)
config-map-generic     → config-map-generic-dev
deployment-generic     → deployment-generic-dev
```

### Kolejność: patches przed transformerami

Skoro wiemy, że patches działają przed nameSuffix, zobaczmy co się dzieje w dev overlaycie:

```
1. Start: Namespace name = "namespace-generic"
2. Patch (op: replace, path: /metadata/name, value: "namespace-dev")
        → Namespace name = "namespace-dev"
3. Transformer nameSuffix — Namespace jest wyjęty spod reguły
        → Namespace name = "namespace-dev"  ✓ finalna nazwa
```

```
1. Start: ConfigMap name = "config-map-generic"
2. Brak patcha na nazwę ConfigMap
3. Transformer nameSuffix: +"-dev"
        → ConfigMap name = "config-map-generic-dev"  ✓ finalna nazwa
```

---

## 8. Dwa podejścia do overlayów — dev vs prod w tym repo

W tym repo celowo zastosowane są **dwa różne podejścia** do budowania środowisk. Każde ma swoje uzasadnienie.

### Podejście 1: nameSuffix (overlay dev)

```yaml
# overlays/dev/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

nameSuffix: -dev                        # ← transformer automatycznie dodaje suffix

patches:
  - patch: |-                           # Namespace zmieniony ręcznie (bo nameSuffix go nie dotyka)
      - op: replace
        path: /metadata/name
        value: namespace-dev
    target:
      kind: Namespace
      name: namespace-generic

  - patch: |-
      - op: replace
        path: /metadata/namespace
        value: namespace-dev
    target:
      kind: Deployment
      name: deployment-generic

  - patch: |-
      - op: replace
        path: /metadata/namespace
        value: namespace-dev
    target:
      kind: ConfigMap
      name: config-map-generic

  - patch: |-
      - op: replace
        path: /spec/replicas
        value: 1
    target:
      kind: Deployment
      name: deployment-generic

  - patch: |-
      - op: replace
        path: /spec/template/spec/volumes/0/configMap/name
        value: config-map-generic-dev
    target:
      kind: Deployment
      name: deployment-generic
```

**Wynik `kubectl kustomize ./overlays/dev`:**

```yaml
# Namespace — zmieniony przez patch (nameSuffix go nie tyka)
kind: Namespace
metadata:
  name: namespace-dev

# ConfigMap — nazwa dodana przez nameSuffix
kind: ConfigMap
metadata:
  name: config-map-generic-dev
  namespace: namespace-dev

# Deployment — nazwa dodana przez nameSuffix, repliki=1
kind: Deployment
metadata:
  name: deployment-generic-dev
  namespace: namespace-dev
spec:
  replicas: 1
  volumes:
  - configMap:
      name: config-map-generic-dev   # ← poprawione przez patch
```

**Kiedy warto:** gdy masz wiele zasobów tego samego rodzaju i chcesz je wszystkie oznaczyć sufiksem środowiska bez pisania patcha dla każdego z osobna.

---

### Podejście 2: ręczne patche (overlay prod)

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

patches:
  - patch: |-
      - op: replace
        path: /metadata/name
        value: namespace-prod
    target:
      kind: Namespace
      name: namespace-generic

  - patch: |-
      - op: replace
        path: /metadata/name
        value: deployment-prod
    target:
      kind: Deployment
      name: deployment-generic

  - patch: |-
      - op: replace
        path: /metadata/namespace
        value: namespace-prod
    target:
      kind: Deployment
      name: deployment-generic

  - patch: |-
      - op: replace
        path: /spec/replicas
        value: 4
    target:
      kind: Deployment
      name: deployment-generic

  - patch: |-
      - op: replace
        path: /metadata/name
        value: configmap-prod
    target:
      kind: ConfigMap
      name: config-map-generic

  - patch: |-
      - op: replace
        path: /metadata/namespace
        value: namespace-prod
    target:
      kind: ConfigMap
      name: config-map-generic

  - patch: |-
      - op: replace
        path: /spec/template/spec/volumes/0/configMap/name
        value: configmap-prod
    target:
      kind: Deployment
      name: deployment-generic
```

**Wynik `kubectl kustomize ./overlays/prod`:**

```yaml
kind: Namespace
metadata:
  name: namespace-prod

kind: ConfigMap
metadata:
  name: configmap-prod
  namespace: namespace-prod

kind: Deployment
metadata:
  name: deployment-prod
  namespace: namespace-prod
spec:
  replicas: 4
  volumes:
  - configMap:
      name: configmap-prod
```

**Kiedy warto:** gdy prod ma zupełnie inne nazwy zasobów (bez spójnego sufixu), lub gdy chcesz mieć pełną, jawną kontrolę nad każdą zmianą.

### Porównanie podejść

| Cecha                  | nameSuffix (dev)              | Ręczne patche (prod)           |
|------------------------|-------------------------------|--------------------------------|
| Ilość kodu             | Mniej — suffix sam się dodaje | Więcej — każda zmiana to patch |
| Czytelność             | Wymaga znajomości reguły      | Jawne i oczywiste              |
| Elastyczność nazw      | Ograniczona (zawsze + suffix) | Pełna dowolność                |
| Wyjątek dla Namespace  | Tak — trzeba patchować ręcznie| Nie ma wyjątków                |

---

## 9. ArgoCD + Kustomize — jak to się spina

ArgoCD to narzędzie do ciągłego dostarczania (GitOps) dla Kubernetes. Obsługuje Kustomize natywnie — wystarczy wskazać katalog overlaya jako źródło aplikacji.

**Jak ArgoCD wykrywa Kustomize:**

ArgoCD automatycznie rozpoznaje, że katalog zawiera Kustomize, gdy znajdzie w nim plik `kustomization.yaml`. Nie trzeba nic konfigurować.

**Konfiguracja aplikacji ArgoCD (przykład):**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: dupa-dev            # nazwa widoczna w ArgoCD UI (z tracking-id w klastrze)
spec:
  source:
    repoURL: https://github.com/...
    path: acm/argo-kustomize-2026/overlays/dev    # ← wskazanie na overlay
    targetRevision: master
  destination:
    server: https://kubernetes.default.svc
    namespace: namespace-dev
```

ArgoCD przy każdym sync wykonuje wewnętrznie `kustomize build ./overlays/dev` i aplikuje wynik na klaster. Widać to w annotacjach zasobów na klastrze:

```yaml
# kubectl get configmap config-map-generic-dev -n namespace-dev -o yaml
metadata:
  annotations:
    argocd.argoproj.io/tracking-id: dupa-dev:/ConfigMap:namespace-dev/config-map-generic-dev
```

Tracking ID ma format: `<nazwa-aplikacji-argo>/<apiVersion>/<kind>:<namespace>/<name>`.

---

## 10. Sync-waves — kolejność wdrożeń

ArgoCD pozwala kontrolować kolejność wdrażania zasobów przez **sync-waves**. Zasoby z niższym numerem są wdrażane wcześniej. Zasoby w tej samej fali są wdrażane równolegle.

Annotacja:

```yaml
annotations:
  argocd.argoproj.io/sync-wave: "-2"   # ujemne = bardzo wcześnie
```

**Kolejność w tym repo:**

```
Fala -2:  Namespace        ← najpierw namespace, bo inne zasoby go potrzebują
Fala  2:  ConfigMap        ← potem ConfigMap
Fala  3:  Deployment       ← na końcu Deployment, który montuje ConfigMap
```

Gdyby Deployment był wdrożony przed ConfigMap, pod mógłby się nie uruchomić (brak ConfigMap do zamontowania).

---

## 11. Co żyje na klastrze

Po wdrożeniu przez ArgoCD na klastrze GKE widać oba środowiska działające równolegle.

### Środowisko dev — namespace `namespace-dev`

```
$ kubectl get all -n namespace-dev

NAME                                         READY   STATUS    RESTARTS
pod/deployment-generic-dev-bf4b665d6-ztqsm   1/1     Running   0

NAME                                     READY   REPLICAS
deployment.apps/deployment-generic-dev   1/1     1           ← 1 replika (dev)
```

```
$ kubectl get configmap -n namespace-dev

NAME                     DATA
config-map-generic-dev   2    ← nazwa z sufiksem -dev (nameSuffix zadziałał)
kube-root-ca.crt         1
```

### Środowisko prod — namespace `namespace-prod`

```
$ kubectl get all -n namespace-prod

NAME                                  READY   STATUS    RESTARTS
pod/deployment-prod-fbbcbfb5f-br2fz   1/1     Running   0
pod/deployment-prod-fbbcbfb5f-jg67b   1/1     Running   0
pod/deployment-prod-fbbcbfb5f-qvl2c   1/1     Running   0
pod/deployment-prod-fbbcbfb5f-ttpcr   1/1     Running   0

NAME                              READY   REPLICAS
deployment.apps/deployment-prod   4/4     4           ← 4 repliki (prod)
```

```
$ kubectl get configmap -n namespace-prod

NAME               DATA
configmap-prod     2    ← nazwa ręcznie ustawiona przez patch
kube-root-ca.crt   1
```

### Wizualizacja — baza → overlaye → klaster

```
                    base/
                    ┌─────────────────────────┐
                    │ namespace-generic        │
                    │ config-map-generic       │
                    │ deployment-generic       │
                    │   replicas: 2            │
                    └────────────┬────────────┘
                                 │
              ┌──────────────────┴──────────────────┐
              │                                     │
     overlays/dev/                         overlays/prod/
     nameSuffix: -dev                      ręczne patche
     ┌──────────────────────┐              ┌──────────────────────┐
     │ namespace-dev        │              │ namespace-prod        │
     │ config-map-generic-dev│             │ configmap-prod        │
     │ deployment-generic-dev│             │ deployment-prod       │
     │   replicas: 1        │              │   replicas: 4         │
     └──────────┬───────────┘              └──────────┬────────────┘
                │                                     │
                ▼                                     ▼
     namespace-dev (GKE)                   namespace-prod (GKE)
     1 pod running                         4 pods running
```

---

## 12. Podsumowanie i dobre praktyki

### Kiedy używać Kustomize

- Masz tę samą aplikację w wielu środowiskach (dev/staging/prod)
- Nie chcesz duplikować YAML-i
- Nie potrzebujesz pełnej siły Helm (dynamiczne pętle, warunkowe bloki)
- Pracujesz w modelu GitOps z ArgoCD lub Flux

### Dobre praktyki

**Baza:**
- Używaj neutralnych, generycznych nazw (`*-generic`, `*-base`)
- Baza powinna być kompletna i poprawna jako standalone
- Synchronizuj referencje wewnętrzne (np. nazwa ConfigMap w volumenie powinna zgadzać się z `metadata.name`)

**Overlaye:**
- Każdy overlay powinien być samowystarczalny — wskazuje bazę i deklaruje wszystkie potrzebne zmiany
- Trzymaj overlaye DRY — tylko to, co naprawdę się różni
- Przy `nameSuffix` pamiętaj, że Namespace jest wyjęty spod reguły — zmień jego nazwę ręcznie przez patch

**Patches:**
- Używaj `target.name` żeby zawęzić patch do konkretnego zasobu
- Ścieżki JSON są czułe na indeksy tablic (`/volumes/0/`) — przy zmianie bazy mogą się rozjechać
- Testuj przed wdrożeniem: `kubectl kustomize ./overlays/dev` pokaże finalny YAML bez aplikowania

**Praca z ArgoCD:**
- Używaj sync-waves żeby kontrolować kolejność: namespace przed zasobami, ConfigMap przed Deploymentem
- Tracking ID w annotacjach pozwala ArgoCD śledzić zasoby między syncami

# Rapport — Lab 4 : packaging du modèle

Binôme : Mayara Labidi & Roua Khribiche · Dataset : german-credit · Modèle : `scoring-model` v10

## 1. Comparatif des tailles

| Image | Taille | CVE HIGH + CRITICAL |
|---|---|---|
| `scoring-api:naive` | 2,2 Go | 197 (194 HIGH, 3 CRITICAL) |
| `scoring-api:optimized` | 428 Mo (535 Mo avant nettoyage) | 55 (55 HIGH, 0 CRITICAL) |
| `scoring-api:bentoml` | 1.44 GB | 98 (98 HIGH, 0 CRITICAL) |

## 2. Comparatif des latences

1000 appels par backend après 10 appels de chauffe, sur un poste WSL (x86_64), lignes réelles de `data/processed/test.csv`.

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 9,571 | 26,890 | 48,065 |
| onnx_python | 0,183 | 0,439 | 0,799 |
| onnx_batch_100 | 0,912 | 2,443 | 4,124 |

Accélération ONNX vs scikit-learn (P50, 1 ligne) : x52,2.

## 3. Interprétation

- **Pourquoi l'image optimisée est-elle plus petite ?**
  - Base `python:3.12-slim` (87 paquets Debian) au lieu de `python:3.12` complet (469 paquets, compilateurs et outils inutiles).
  - Build multi-stage : les dépendances sont installées dans un stage `builder`, seul `/deps` est copié dans l'image finale.
  - Nettoyage de `/deps` : `--no-compile`, suppression des dossiers `tests/` et `__pycache__`, soit 535 Mo → 428 Mo.
  - Pas de MLflow, scikit-learn ni skl2onnx : l'image n'exécute que le graphe ONNX.
  - Liste blanche `.dockerignore` : ni `.git`, ni `data/`, ni `.env` ne partent dans l'image.
- **Pourquoi ONNX est-il plus rapide que scikit-learn ?**
  - Pour une ligne, le pipeline scikit-learn est dominé par un surcoût fixe : validation du DataFrame, sélection des colonnes par nom, un appel Python par transformateur.
  - ONNX Runtime exécute le graphe complet (prétraitement et modèle) en code natif, sans cette couche Python.
  - Le lot de 100 lignes coûte 0,912 ms, soit environ 9 µs par ligne contre 183 µs pour une ligne seule : le surcoût fixe est amorti.
  - Les prédictions sont identiques (écart max 8,7·10⁻⁸, 100 % de décisions identiques).
- **Que montrent les scans Trivy et ModelScan ?**
  - Trivy : le nombre de CVE suit le nombre de paquets de l'image. La naïve compte 197 CVE HIGH+CRITICAL, dont 3 CRITICAL, la BentoML 98 et l'optimisée 55, sans CRITICAL. Ces nombres changent avec la base de vulnérabilités (scan du 29/11/2026, Trivy 0.75.0).
  - ModelScan : le modèle ONNX ne pose aucun problème, mais ModelScan ne le lit pas : il est sûr par construction (graphe protobuf déclaratif, sans code). Sur le pickle piégé de la démo, il détecte l'appel dangereux à `os.system` (CRITICAL), alors qu'il ne signale rien sur le pickle sain.
  - L'image naïve embarque aussi le `.env` et tourne en root : ce risque n'apparaît dans aucun scan de CVE.

## 4. Choix recommandé

L'image `scoring-api:optimized` (FastAPI + ONNX Runtime) :

- la plus petite (428 Mo) et la moins exposée (55 CVE, aucune CRITICAL) ;
- la plus rapide (0,18 ms par prédiction contre 9,6 ms) ;
- non-root (UID 10001), avec HEALTHCHECK, et modèle figé dans l'image : une image = une version du modèle, donc rollback simple et démarrage sans accès à MLflow ;
- un format de modèle sans exécution de code (ONNX), contrairement à un pickle ;
- un schéma d'entrée généré depuis `dataset.yaml`, avec un 422 sur toute requête invalide.

La variante BentoML est plus lourde (scikit-learn, SciPy) et exécute le pipeline scikit-learn, donc plus lente. Elle apporte un cadre (model store, packaging) utile surtout pour des équipes qui servent beaucoup de modèles différents.

## 5. Pistes d'amélioration

- Image distroless ou base minimale (Chainguard, Alpine) pour réduire encore les CVE de l'OS.
- Retirer `uvicorn[standard]` (uvloop, httptools, watchfiles) pour gagner environ 25 Mo, au prix d'une boucle d'événements un peu moins rapide.
- Quantization INT8 : peu d'intérêt ici (modèle de 11 ko), mais utile pour un modèle plus gros.
- Plusieurs workers uvicorn, ou l'autoscaling du Lab 5, car la latence sous charge vient de la file d'attente d'un seul worker, pas du modèle.
- Épingler l'image de base par digest et lancer Trivy dans la CI (Module 6) avec échec sur CRITICAL.
- Précharger le modèle dans un Init Container, ou le charger depuis le Registry en version immuable.
- Mettre à jour Trivy (0.76.2 disponible).

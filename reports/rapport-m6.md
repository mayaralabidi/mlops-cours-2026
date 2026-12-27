# Rapport — Lab 6 : CI/CD/CT de bout en bout

Binôme : Mayara Labidi & Roua Khribiche  
Fork : `mayaralabidi/mlops-cours-2026`  
Dataset : `german-credit`  
Image en production : `ghcr.io/mayaralabidi/mlops-cours-2026/scoring-api:2.1.5`  
Version du modèle `@champion` dans MLflow : `12`

## 1. Architecture

Le projet met en place une chaîne CI/CD/CT permettant d'automatiser les tests, la construction des images Docker, le déploiement des modèles et leur réentraînement lorsque les données présentent une dérive.

### Architecture générale

```text
                         DEVELOPPEUR
                              |
                              v
                         Git / GitHub
                              |
                              v
                    GitHub Actions (CI)
                       /          \
                      v            v
                    Tests      Docker Build
                                  |
                                  v
                                 GHCR
                                  |
                                  v
                           Git (staging)
                                  |
                                  v
                               Argo CD
                                  |
                                  v
                            KServe Staging
                                  |
                                  v
                         Vérification de l'API
                                  |
                                  v
                             Git (prod)
                                  |
                                  v
                               Argo CD
                                  |
                                  v
                          KServe Production
```

### Chaîne de réentraînement continu

```text
                       Données récentes
                              |
                              v
                           Evidently
                              |
                              v
                       Rapport de dérive
                              |
                              v
                          Webhook CT
                              |
                              v
                     Kubeflow Pipelines
                              |
                              v
                      Ingestion des données
                              |
                              v
                     Validation des données
                              |
                              v
                    Entraînement du challenger
                              |
                              v
                      Évaluation du modèle
                              |
                              v
                        Promotion Gate
                              |
                              v
                        MLflow Registry
                              |
                              v
                         Alias @champion
                              |
                              v
                          Export ONNX
                              |
                              v
                              Git
                              |
                              v
                      GitHub Actions (CI)
                              |
                              v
                             GHCR
                              |
                              v
                    Staging → Canary → Production
```

### Rôle des composants et flux

- Git : conserve le code source, les fichiers de configuration, les manifests Kubernetes, les overlays et les métadonnées du modèle.
- GitHub Actions : récupère le code depuis Git, exécute les tests, construit les images Docker et les publie dans GHCR.
- GHCR (GitHub Container Registry) : stocke les images Docker utilisées par les déploiements Kubernetes.
- Argo CD : surveille le dépôt Git et récupère les modifications des manifests Kubernetes. Il synchronise ensuite l'état du cluster avec l'état déclaré dans Git.
- KServe : déploie et expose les modèles de machine learning dans les environnements staging et production.
- Evidently : compare les données récentes aux données de référence et détecte les changements de distribution.
- Webhook CT : reçoit les événements de dérive et déclenche le pipeline de réentraînement.
- Kubeflow Pipelines (KFP) : orchestre les étapes d'ingestion, de validation, d'entraînement, d'évaluation et de promotion.
- MLflow : conserve les expériences, les artefacts, les versions des modèles et l'alias `@champion`.

GitHub Actions pousse les images Docker vers GHCR et les modifications de déploiement vers Git.

Argo CD tire les manifests depuis Git et applique les changements dans Kubernetes.

KServe utilise les images référencées dans les manifests Kubernetes pour servir les modèles.

Evidently transmet les informations de dérive au webhook CT. Le webhook déclenche KFP, qui utilise MLflow pour enregistrer et promouvoir les modèles.

## 2. Temps du cycle

La démonstration CT a été réalisée le 27 décembre 2026.

Une simulation de dérive a été exécutée avec un facteur de 1.2 afin de produire un changement de distribution tout en conservant la conformité des données.

Evidently a détecté une dérive sur trois variables :

- `duration`
- `credit_amount`
- `age`

La part des variables en dérive était de 15 %.

### Identifiants des exécutions

Run MLflow de détection :

`5ad70f9a809645559694c5f51008f791`

Run Kubeflow :

`3890478e-a8f4-4213-9c8f-bbcc3ffeb64c`

Version promue dans MLflow :

`12`

Run ID du modèle promu :

`18cf2db0f1b54df09711cab639f46ae7`

Commit local du modèle :

`97655bd`

Message du commit :

`ct: promote scoring-model v12`

### Mesure des durées

| Étape                                 | Début       | Fin                               | Durée                                       |
| ------------------------------------- | ----------- | --------------------------------- | ------------------------------------------- |
| Dérive détectée → run KFP lancé       | 20:56:12    | 20:56 environ                     | Quelques secondes, durée exacte non mesurée |
| Pipeline CT (ingest → gate)           | Après 20:56 | Avant la confirmation `SUCCEEDED` | Non mesurée                                 |
| Commit du modèle → image publiée (CI) | Non exécuté | Non exécuté                       | Non applicable                              |
| Image publiée → staging servi         | Non exécuté | Non exécuté                       | Non applicable                              |
| Canary 10 % → promotion 100 %         | Non exécuté | Non exécuté                       | Non applicable                              |
| **Cycle complet**                     | 20:56:12    | Cycle non terminé                 | Non disponible                              |

Le pipeline CT a terminé avec succès et a promu la version 12 dans MLflow.

La validation des données a également réussi avec 67 contrôles sur 67 et aucun échec.

L'export ONNX a ensuite été exécuté manuellement. Il a produit un fichier de 11,1 kB et des métadonnées correspondant à la version 12.

Le commit local a été créé, mais le push vers GitHub a été refusé car la branche distante contenait des commits plus récents.

La chaîne CI/CD jusqu'à la production n'a donc pas été terminée pendant cette exécution. Les durées de publication, de staging et de promotion en production ne sont pas disponibles.

### Analyse du temps du cycle

Le temps du pipeline CT comprend l'ingestion des données, leur validation, l'entraînement du challenger, son évaluation et la décision de la gate.

Les étapes suivantes dépendent de GitHub Actions, de la construction de l'image Docker et de la synchronisation Argo CD.

Pour réduire le temps global, plusieurs optimisations sont possibles :

- Utiliser le cache Docker pour éviter de reconstruire les mêmes dépendances.
- Exécuter les tests indépendants en parallèle.
- Mettre en cache les dépendances Python.
- Optimiser les ressources allouées à Kubeflow et Kubernetes.
- Automatiser la synchronisation Git et la publication des images.
- Réduire les téléchargements répétés des artefacts MLflow.

## 3. Gates et décisions

### Gate de promotion KFP

La gate `promotion-gate` vérifie que le challenger respecte les critères de performance et de coût avant de remplacer le champion.

Les données utilisées pendant cette exécution provenaient du jeu German Credit avec une dérive simulée.

Résultats de la validation des données :

| Indicateur                   | Résultat    |
| ---------------------------- | ----------- |
| Nombre de contrôles          | 67          |
| Contrôles réussis            | 67          |
| Contrôles échoués            | 0           |
| Nombre de lignes             | 1000        |
| Part des variables en dérive | 15 %        |
| Variables concernées         | 3           |
| État final du pipeline       | `SUCCEEDED` |

Les trois variables détectées en dérive étaient `duration`, `credit_amount` et `age`.

Le facteur de simulation 1.2 a permis de conserver les données dans les limites du contrat Great Expectations.

La version 12 du modèle a été promue dans MLflow sous l'alias `@champion`.

Les métriques comparatives détaillées du champion et du challenger, notamment la métrique de performance et le coût, doivent être relevées dans le rapport de la gate KFP. L'état `SUCCEEDED` confirme la réussite du pipeline, mais ne suffit pas à documenter ces valeurs numériques.

### Canary

La stratégie GitOps prévue utilise un déploiement progressif.

Le Canary commence par diriger 10 % du trafic vers la nouvelle révision, tandis que 90 % du trafic reste dirigé vers la version précédente.

Le système effectue ensuite une analyse des prédictions de la nouvelle révision. Le mécanisme prévu vérifie 50 prédictions et ne tolère aucune erreur.

Si l'analyse réussit, le trafic peut être transféré à 100 % vers la nouvelle version. En cas d'échec, le système doit conserver l'ancienne version et effectuer un retour arrière.

Pour cette exécution, la promotion du modèle version 12 dans MLflow est confirmée. Cependant, le push Git ayant été refusé, la publication de l'image et le déploiement Canary correspondant n'ont pas été validés.

La décision finale du Canary n'a donc pas été enregistrée.

## 4. Points d'attention

### Sécurité du webhook

Le webhook utilise un jeton `CT_WEBHOOK_TOKEN` pour authentifier les requêtes entrantes.

Ce jeton est chargé depuis le fichier `.env` à l'aide des variables d'environnement.

Il ne doit jamais être ajouté au dépôt Git ni affiché dans les logs.

Le webhook doit être accessible uniquement aux services autorisés. En production, il faudrait utiliser HTTPS, renforcer l'authentification et limiter l'accès au niveau réseau.

### Promotion du modèle

La promotion du modèle dépend de la gate KFP.

Cette gate automatise la décision à partir des métriques et des seuils définis dans le pipeline.

Une validation humaine peut être ajoutée avant le déploiement en production lorsque les conséquences métier sont importantes.

### Retour arrière

En cas d'échec du Canary, le trafic doit revenir vers l'ancienne révision stable.

Le retour arrière doit également être enregistré dans Git afin qu'Argo CD ne réapplique pas une configuration incorrecte.

Il faut maintenir la cohérence entre :

- L'alias `@champion` dans MLflow.
- La version du modèle exportée dans ONNX.
- L'image Docker utilisée par KServe.
- La configuration des overlays Kubernetes dans Git.

### Gestion des secrets

Les paramètres de connexion et le jeton du webhook sont chargés depuis les variables d'environnement.

Le fichier `.env` doit rester local et être exclu du dépôt Git.

Les utilisateurs et services qui accèdent aux secrets doivent disposer uniquement des permissions nécessaires.

En production, les secrets devraient être stockés dans un gestionnaire dédié comme HashiCorp Vault ou un service cloud équivalent.

### Traçabilité

Chaque modèle doit pouvoir être relié à son run MLflow, à son commit Git, à son image Docker et à son déploiement Kubernetes.

Cette traçabilité permet d'identifier la version utilisée en production et de reproduire une exécution en cas de problème.

## 5. Différences avec la production

Plusieurs améliorations seraient nécessaires pour utiliser cette architecture dans un environnement réel.

- Secrets managés : utiliser un gestionnaire de secrets centralisé pour éviter de conserver les identifiants dans des fichiers locaux.
- Bot dans Kubernetes : déployer le webhook dans le cluster avec un compte de service et un jeton GitHub limité aux permissions nécessaires.
- Pull Requests : faire proposer les changements du modèle par une Pull Request plutôt que de pousser directement les commits sur `main`. Une validation peut être exigée avant la fusion.
- Environnements séparés : isoler les environnements de développement, staging et production avec des permissions et des ressources distinctes.
- Disaster Recovery : mettre en place des sauvegardes des modèles, des artefacts MLflow et des configurations Kubernetes, ainsi que des procédures de restauration.
- Audit : conserver un historique des décisions de promotion, des changements de configuration et des déploiements.
- Métriques métier : surveiller les erreurs de prédiction, le coût des erreurs et l'impact des modèles sur les utilisateurs.
- Données récentes : utiliser des données réelles et correctement étiquetées pour évaluer les nouveaux modèles.
- Monitoring : surveiller les performances de l'API, les ressources Kubernetes, les temps de réponse et la dérive des données.
- Sécurité : ajouter des contrôles d'accès, une rotation des jetons, une gestion des certificats et une journalisation des opérations sensibles.
- Validation des déploiements : ajouter des tests de fumée et des contrôles de santé après chaque mise en production.
- Déploiement progressif : utiliser plusieurs étapes de promotion, par exemple 10 %, 50 % puis 100 %, avec une analyse à chaque étape.

## 6. Captures d'écran

Les captures suivantes permettent de démontrer le fonctionnement des différents composants.

### 6.1 Argo CD

Capture des Applications :

- `scoring-staging`
- `scoring-prod`

Les états attendus sont `Synced` et `Healthy`.

### 6.2 Kubeflow Pipelines

Capture du run CT réussi dans l'expérience `scoring-ct`.

Le run à documenter est :

`3890478e-a8f4-4213-9c8f-bbcc3ffeb64c`

La capture doit montrer les étapes du pipeline, leur état et le rapport de la promotion-gate.

### 6.3 GitHub Actions

Capture de l'onglet Actions montrant l'exécution réussie de la CI, notamment les tests, la construction de l'image et la publication dans GHCR.

### 6.4 Canary Kubernetes

Capture de la commande :

```bash
kubectl get isvc -n scoring
```

Pendant le Canary, la capture doit montrer la répartition du trafic entre la révision précédente et la nouvelle révision.

### 6.5 Production

Capture de l'InferenceService après la promotion à 100 %, montrant que la nouvelle révision sert le trafic de production.

### Bilan

Le pipeline de réentraînement continu a détecté une dérive sur trois variables et a terminé avec succès.

La validation des données a réussi avec 67 contrôles sur 67. Le modèle version 12 a été promu dans MLflow sous l'alias `@champion`, puis exporté au format ONNX.

Le commit local du modèle a été créé. La synchronisation avec GitHub a toutefois nécessité une résolution de l'historique distant. La chaîne de déploiement jusqu'au Canary et à la production reste à valider.

Ce laboratoire a permis de mettre en place les bases d'une architecture MLOps intégrant CI, CD, CT, validation des données, suivi des modèles, déploiement progressif et gestion des versions.

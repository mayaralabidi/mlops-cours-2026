# Rapport de conformité — AI Act et RGPD — `scoring-model` v14

Binôme : Mayara Labidi & Roua Khribiche · Date : 2 janvier 2027 · Système : API `scoring-api`, InferenceService `scoring-model`, namespace `scoring` (cluster kind de laboratoire)

## 1. Classification du risque

- **Usage pédagogique actuel** : rien n'est mis sur le marché ni utilisé pour de vraies décisions. Nous considérons qu'aucune obligation de l'AI Act ne s'applique à ce prototype.
- **Usage réel visé** : système à **haut risque** (règlement (UE) 2024/1689, annexe III, point 5 b : évaluation de la solvabilité des personnes physiques).
- **Échéance** : les obligations « haut risque » de l'annexe III s'appliquent à partir du 2 décembre 2027 (règlement (UE) 2026/1744).
- **Déjà applicables** : le RGPD, dont l'article 22 sur les décisions automatisées, et, depuis le 20 novembre 2026, les règles nationales transposant la directive (UE) 2023/2225 (article 18 : intervention humaine, explication, contestation).

## 2. Checklist AI Act

| Obligation (système à haut risque) | Comment le projet y répond | Preuve |
|---|---|---|
| Gestion des risques (art. 9) | Partiel : gates de promotion, garde-fous du canary, rollback, alertes. Pas de registre formel des risques. | `reports/m7/`, `monitoring/scoring-alerts.yaml`, `monitoring/runbooks.md` |
| Données et gouvernance des données (art. 10) | Partiel : données versionnées, contrat `dataset.yaml`, mesure d'équité. Données de 1973-1975, attributs sensibles de qualité incertaine. | `dataset.yaml`, `dvc.lock`, `reports/fairness_baseline.json` |
| Documentation technique (art. 11) | Partiel : Model Card et rapports versionnés dans Git. Pas le dossier complet de l'annexe IV. | `model-card/model-card.md` |
| Journalisation (art. 12) | Partiel : chaque prédiction est journalisée en JSON, avec rétention de 72 h et stockage éphémère. Insuffisant pour un usage réel (au moins six mois, art. 19 et 26). | `packaging/app/serve.py`, configuration Loki |
| Transparence (art. 13) | Partiel : usage prévu, limites, performances et explications documentés. Pas de notice destinée à un déployeur. | Model Card, `reports/explanations_local.md` |
| Contrôle humain (art. 14) | Non couvert pour les décisions individuelles. La revue par le binôme et la décision sur le canary concernent les versions, pas les demandes. | Pull requests, `reports/m7/` |
| Exactitude, robustesse, cybersécurité (art. 15) | Partiel : ROC AUC 0,809, coût métier 108, suivi du drift, image durcie, scans, RBAC, secrets synchronisés. 21 vulnérabilités HIGH subsistent. | `reports/metrics.json`, `reports/trivy_distroless.txt`, `k8s/` |

## 3. Preuves produites

| Fichier | Ce qu'il montre |
|---|---|
| `reports/trivy_critical.txt`, `reports/trivy_distroless.txt` | 66 vulnérabilités HIGH sur l'image d'origine, 21 sur l'image durcie, 0 CRITICAL |
| `reports/modelscan_pickle.txt`, `reports/modelscan_onnx.txt` | Le pickle piégé est détecté (1 CRITICAL) ; rien sur l'ONNX, que ModelScan n'analyse pas |
| `reports/fairness_baseline.json`, `reports/fairness_mitigated.json` | Disparités par attribut sensible et coût des atténuations |
| `reports/shap_summary_bar.png`, `reports/shap_beeswarm.png`, `reports/shap_waterfall_*.png`, `reports/explanations_local.md` | Explications globales et individuelles |
| `model-card/model-card.md` | Usage, limites, métriques, considérations éthiques |
| `k8s/rbac-scoring.yaml` | Identité à droits minimaux (appliquée à l'API de production après fusion de la PR) |
| `k8s/mlflow-creds-source.yaml` | Synchronisation des identifiants S3 sans valeur secrète dans Git |
| `reports/rapport-m7.md` | Surveillance, alerte de drift, canary et rollback |

## 4. Écarts identifiés

- **Équité** : les trois attributs sensibles ont un ratio d'acceptation inférieur à 0,8 (age 0,572 ; personal_status 0,378 ; foreign_worker 0,732). Aucune atténuation n'est déployée.
- **Petits groupes** : trois groupes de moins de 30 demandes ne permettent pas de conclure.
- **Traitement différencié** : pour la demande 278, le seul changement de l'âge à moins de 25 ans inverse la décision.
- **Données** : anciennes, peu représentatives, codage incertain de `personal_status`.
- **Contrôle humain** : aucune procédure d'examen ou de contestation d'un refus.
- **Organisation** : pas de comité d'éthique, de système de gestion de la qualité, ni de conservation de la documentation pendant 10 ans.
- **Analyses d'impact** : ni AIPD ni analyse d'impact sur les droits fondamentaux.
- **Journaux** : données personnelles journalisées ; rétention à concilier entre minimisation et traçabilité.

## 5. Recommandations

Avant tout usage réel :

1. Collecter des données récentes et représentatives, et vérifier les attributs sensibles.
2. Traiter les disparités (atténuation validée sur plus de données) et en documenter le choix.
3. Mettre en place l'examen humain, l'explication des motifs et la contestation.
4. Réaliser l'AIPD (RGPD art. 35) et l'analyse d'impact sur les droits fondamentaux (AI Act art. 27).
5. Conserver les journaux au moins six mois, avec accès restreint et protection des données.
6. Constituer la documentation technique, réaliser l'évaluation de conformité et enregistrer le système dans la base de l'UE.
7. Auditer chaque année l'équité et la sécurité.

## Sources

- Règlement (UE) 2024/1689 (AI Act) : https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- Règlement (UE) 2026/1744 (Digital Omnibus on AI), résumé du Parlement européen : https://oeil.europarl.europa.eu/oeil/en/document-summary?id=1910754
- Règlement (UE) 2016/679 (RGPD) : https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Directive (UE) 2023/2225 sur le crédit aux consommateurs : https://eur-lex.europa.eu/eli/dir/2023/2225
- CJUE, C-634/21 (SCHUFA), 7 décembre 2023.

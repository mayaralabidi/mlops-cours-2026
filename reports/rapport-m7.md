# Rapport — Lab 7 : monitoring du modèle de scoring

## 1. Architecture déployée

```
Git (main) → CI → GHCR → Argo CD → KServe/Knative : scoring-model (API 2.1.10, /predict, /metrics)

API --/metrics (15 s, PodMonitor)--> Prometheus --règles--> Alertmanager --> Slack
API --logs JSON--> Alloy --> Loki
CronJob drift (référence DVC sur S3 + demandes lues dans Loki)
    --> Pushgateway --> Prometheus
    --> rapport HTML sur S3
Prometheus + Loki --> Grafana (dashboard scoring-overview)
calc_drift.py (poste) --> webhook CT (Lab 6) --> pipeline KFP --> Git (canary)
```

## 2. Instrumentation et dashboard

| Métrique | Type | Labels | Question |
|---|---|---|---|
| `http_requests_total` | Counter | method, handler, code | Trafic, erreurs 5xx, rejets 422 |
| `ml_inference_latency_seconds` | Histogram | aucun | Latence P95/P99 |
| `ml_predictions_total` | Counter | model, version, outcome | Nombre et part des refus |
| `ml_prediction_score` | Histogram | aucun | Distribution des scores |
| `ml_predictions_by_group_total` | Counter | attribute, group, outcome | Refus par groupe sensible |
| `ml_model_info` | Info | model, model_version, api_version, threshold | Version et seuil servis |


Trafic normal vs Pendant le drift :
![capture1](image.png)
![capture2](image-1.png)

## 3. Alertes

| Alerte | Condition (résumé) | Sévérité | Runbook (`monitoring/runbooks.md`) |
|---|---|---|---|
| ScoringHighLatency | `scoring:latency_p95:5m > 0.2` pendant 5 min | warning | `#scoringhighlatency` |
| ScoringErrorBudgetBurn | taux de 5xx > 14.4 × 0.005 (1 h et 5 min) ou > 6 × 0.005 (6 h et 30 min), pendant 2 min | critical | `#scoringerrorbudgetburn` |
| ScoringDataDrift | `ml_drift_detected == 1` pendant 5 min | warning | `#scoringdatadrift` |
| ScoringPositiveRateShift | écart de refus 5 min / 6 h > 0.10, avec du trafic, pendant 5 min | warning | `#scoringpositiverateshift` |
| ScoringNoReplicaAvailable | moins d'un pod disponible pendant 2 min | critical | `#scoringnoreplicaavailable` |
| ScoringDriftJobStale | dernière publication > 2700 s, pendant 5 min | warning | `#scoringdriftjobstale` |

Une alerte de burn rate mesure la vitesse à laquelle le budget d'erreur du SLO (99,5 %) est consommé. La double fenêtre évite d'alerter pour un pic très bref et permet à l'alerte de s'arrêter rapidement après l'incident, contrairement à un seuil brut.

## 4. Démo drift → alerte → ré-entraînement

Avant le drift (job `manual-run-1`, rapport `drift-20270101T183918Z`) : 5000 demandes, 0/20 variables en dérive, PSI maximal 0,150 (`credit_amount`).

| Horodatage (01/01/2027) | Événement |
|---|---|
| ≈ 20:40 | début du trafic dérivé (age × 0,6, credit_amount × 2,5) |
| 20:45 | job de drift : 2/20 variables en dérive (age, credit_amount) |
| 20:51 | alerte ScoringDataDrift Firing, notification Slack reçue |
| 21:20 | webhook CT : run KFP `1a676ceb-38c8-40d9-9670-aa54bf595c93` SUCCEEDED (modèle v13), déploiement échoué au téléchargement depuis MLflow |
| 23:00 | relance après désactivation du téléchargement multipart : run `b7605f8f-aa2d-418f-9dc7-049e2401eacd` SUCCEEDED (modèle v14), canary 10 % poussé ; PSI age = 4,166, credit_amount = 1,458 |

## 5. Analyse du canary

Stable : `scoring-model-predictor-00007` (2.1.9) ; canary : `scoring-model-predictor-00008` (2.1.10, modèle v14). Fenêtre : 5 min.

| Garde-fou | Canary 10 % | Canary 50 % |
|---|---|---|
| Observabilité | PASS (up=1) | PASS (up=1) |
| Volume (stable / canary) | PASS (3233 / 320) | PASS (3122 / 1636) |
| Erreurs 5xx | PASS (0 %) | PASS (0 %) |
| Latence P95 | PASS (4,8 ms) | PASS (4,8 ms) |
| PSI des scores (max 0,25) | PASS (0,211) | PASS (0,181) |
| Taux de refus canary / stable | PASS (63,9 % / 61,5 %) | PASS (61,9 % / 61,8 %) |
| Décision | CONTINUE | PROMOTE |

Décisions appliquées avec `canary_analysis.py --apply --push` : commits `58bc470` (50 %) puis `851424a` (100 %).

### Rollback d'un canary défectueux

L'image `2.0.0`, sans `/metrics`, a été déployée en canary à 10 % (commit `05a93df`). Analyse : observabilité FAIL (canary non scrapé, up=0), les cinq autres garde-fous en WAIT (0 requête mesurée sur le canary). Décision : ROLLBACK (commit `6f4cb39`), tout le trafic revenant à la révision stable `scoring-model-predictor-00008` (2.1.10, modèle v14).

État final : version de staging redéployée à 100 % (`LATEST 100`, révision `scoring-model-predictor-00010`).

## 6. Améliorations à prévoir

- Faire tourner le service de ré-entraînement dans le cluster, appelé directement par Alertmanager.
- Joindre les labels réels, qui arrivent avec retard, pour mesurer la performance du modèle.
- Rendre le stockage de Loki et Prometheus persistant, en gardant une rétention courte des données personnelles.
- Séparer les alertes critiques dans un canal Slack distinct.

## Remarque sur `make check-m7` (14/15)

La vérification du dashboard échoue car le script exécute `test -f` dans le conteneur Grafana, qui ne fournit pas cette commande (`exec: "test": executable file not found in $PATH`). Le dashboard `scoring-overview` est bien chargé : l'API Grafana (`/api/dashboards/uid/scoring-overview`) le renvoie, et il apparaît sur les captures.

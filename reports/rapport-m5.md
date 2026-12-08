# Rapport — Lab 5 : serving avec KServe

Binôme : Mayara Labidi & Roua Khribiche · Dataset : german-credit · Modèle : `scoring-model` v10 ·
Seuil de décision servi : 0,3182

## 1. Résumé

L'image FastAPI + ONNX Runtime du Lab 4 est déployée en InferenceService `scoring-model` (mode Knative, Kourier, passerelle `http://localhost:30080` avec en-tête Host) dans le namespace `scoring`. L'autoscaler Knative (KPA) pilote le nombre de pods sur le débit (`rps`, cible 200 par pod, de 0 à 5 pods). Un canary 90/10 a déployé l'image 2.0.0 (même modèle v10, route `/version` en plus), promue à 100 % à la fin du lab. Le seuil servi (0,3182) est celui du run d'entraînement du champion.

## 2. Benchmark de latence

Requêtes `/predict` seulement. Run 1 : 1 processus Locust ; runs 2 et 3 : `--processes 4`.

| Run      | Requêtes | RPS   | P50 (ms) | P95 (ms) | P99 (ms) | Erreurs (%) |
| -------- | -------- | ----- | -------- | -------- | -------- | ----------- |
| run_100  | 51219    | 417.5 | 12       | 96       | 240      | 0.00        |
| run_500  | 152529   | 815.2 | 310      | 760      | 1600     | 0.01        |
| run_1000 | 153127   | 817.6 | 850      | 1700     | 3700     | 0.01        |

Point de saturation : le débit plafonne à environ 816 requêtes/s dès 500 utilisateurs. De 500 à 1000 utilisateurs, le RPS ne bouge plus alors que le P50 passe de 310 à 850 ms et le P99 de 1,6 à 3,7 s : les utilisateurs supplémentaires allongent seulement les files d'attente. Le RPS max mesuré sur ce poste est donc d'environ 800 requêtes/s.

Précautions de mesure :

- Un premier run à 1000 utilisateurs avec un seul processus Locust a déclenché l'alerte « CPU usage too high » : il mesurait le générateur de charge. Il a été refait avec 4 processus, c'est celui du tableau.
- Les P99 sont plus élevés que les ordres de grandeur du sujet (P99 < 100 ms au run 1) : le début du run inclut le démarrage de pods depuis zéro, et Locust, Docker, kind et les pods partagent une seule machine WSL.
- Les erreurs sont des 502 (Bad Gateway), entre 8 et 14 par run, probablement pendant la montée en charge de l'autoscaler.

## 3. Scale-up observé

| Run      | Pods (max observé)                             | CPU moyen par pod      | Temps pour atteindre ce nombre de pods |
| -------- | ---------------------------------------------- | ---------------------- | -------------------------------------- |
| run_100  | non relevé                                     | non relevé             | non relevé                             |
| run_500  | non relevé                                     | non relevé             | non relevé                             |
| run_1000 | 5 (= `maxReplicas`, relevé juste après le run) | non relevé sous charge | non relevé                             |

Le KPA affichait `DESIREDSCALE 5` et `ACTUALSCALE 5` après le dernier run : l'autoscaler a atteint `maxReplicas`. Le `kubectl top` pris à ce moment l'a été après l'arrêt de la charge (kserve-container entre 4 et 19 m CPU), ce ne sont donc pas des valeurs sous charge.

Scale-to-zero : les pods étaient à 0 (`NoTraffic`) au contrôle suivant la mise à jour de l'autoscaling ; le délai exact n'a pas été chronométré (théorie du sujet : environ 2 minutes). Démarrage à froid mesuré avec `curl -w` : 7,27 s pour le premier appel, 0,003 s pour le second.

## 4. Analyse canary

- Répartition observée sur 200 requêtes : 185 × 1.0.0 / 15 × 2.0.0.
- Cohérence avec 90/10 : l'attendu est 180 / 20 ; la v2 reçoit 7,5 % au lieu de 10 %, soit 5 requêtes de moins que l'espérance. Sur 200 tirages, cet écart reste dans la variance statistique (le sujet accepte 12 à 28 pour la v2). Les adresses dédiées ont confirmé les versions : `latest-` répond `{"version":"2.0.0","model_version":"10"}` et `prev-` répond `api_version` 1.0.0.
- Décision : promotion à 100 %. La v2 sert le même modèle (v10, même seuil) que la v1, donc mêmes prédictions ; seule la route `/version` s'ajoute. Après promotion, 200 requêtes sur 200 ont été servies par la 2.0.0. La décision a été prise à la main, sans surveillance automatique des métriques : c'est l'objet des Labs 6 et 7.

## 5. Points d'amélioration

- Autoscaler : baisser `scaleTarget` ou passer à `scaleMetric: concurrency`, car le goulot est l'unique worker uvicorn d'un pod, pas le modèle (0,07 ms d'inférence).
- Plusieurs workers uvicorn par pod, et des limites CPU adaptées.
- Batching : l'API accepte jusqu'à 1000 demandes par requête, ce qui divise le coût par prédiction.
- `minReplicas: 1` aux heures ouvrées pour éviter un démarrage à froid de plus de 7 s.
- Mesurer proprement : relever pods et CPU sous charge pendant chaque run, et séparer le générateur de charge de la machine qui héberge le cluster, pour savoir si le plateau vient du CPU du poste (hypothèse la plus probable ici, non mesurée).
- Canary automatisé : promotion ou rollback décidés sur les métriques (taux d'erreur, latence), via Git (Labs 6 et 7).

## 6. (Optionnel) Comparatif des serveurs et bonus batch

Non réalisé : l'étape 8 (Triton et BentoML) est optionnelle et Triton est très lourd (image d'environ 6 Go compressés) pour ce poste.

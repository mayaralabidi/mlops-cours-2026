# Model Card — `scoring-model` v14 (score de risque pour les demandes de crédit à la consommation)

Binôme : Mayara Labidi & Roua Khribiche · Dataset : german-credit · Date : 2 janvier 2027 ·
Statut : prototype pédagogique, non utilisé pour de vraies décisions

## 1. Détails du modèle

- **Nom / version** : `scoring-model` v14, alias `champion` (MLflow), run `0d7a1928443d40fbb96e71a7d36554e0`.
- **Type** : Pipeline scikit-learn : prétraitement (dont encodage one-hot des 13 variables catégorielles) + régression logistique. Les hyper-paramètres sont consignés dans le run MLflow.
- **Sortie et décision** : probabilité de la classe `bad` ; refus si P(bad) ≥ 0,3182 (`decision_threshold` du run, choisi pour le coût métier : un faux négatif coûte 5, un faux positif 1).
- **Artefacts** : modèle skops (Registry), export ONNX (opset 17, SHA-256 `2232279868cf4f2259189cf2b1e8ffe217fc4f0ebb528aea0eef9ea8d8c64ee2`, exporté le 2027-01-01), images Docker `scoring-api`.
- **Traçabilité** : données versionnées avec DVC, runs et Registry MLflow, code et déploiement dans Git (`mayaralabidi/mlops-cours-2026`), ré-entraînement par le pipeline KFP `b7605f8f-aa2d-418f-9dc7-049e2401eacd`.
- **Auteurs / contact / licence / citation des données** : Mayara Labidi et Roua Khribiche. Données sous licence CC BY 4.0 : Hofmann, H. (1994), Statlog (German Credit Data), UCI Machine Learning Repository, https://doi.org/10.24432/C5NC77

## 2. Usage prévu

- **Usage primaire** : démontrer et auditer une chaîne MLOps de scoring de crédit dans un cadre pédagogique.
- **Utilisateurs visés** : étudiants, enseignants, personnes chargées de l'audit du prototype.
- **Usages interdits (hors périmètre)** :
  - refuser ou accorder automatiquement un crédit à une personne réelle ;
  - fixer un taux d'intérêt ou un plafond à partir du score ;
  - appliquer le modèle à un autre pays, une autre époque ou une autre population ;
  - réutiliser le score pour l'assurance, le logement ou l'emploi ;
  - utiliser les attributs sensibles pour cibler ou écarter un groupe.

## 3. Facteurs

- **Attributs sensibles** (`dataset.yaml`) : `age` (<25, >=25), `personal_status`, `foreign_worker`.
- **Le modèle les utilise-t-il directement ?** Oui, les trois font partie des variables d'entrée.
- **Proxies** (AUC du test de proxy) :

| Attribut        | AUC sans la colonne | Variables les plus révélatrices                            |
| --------------- | ------------------- | ---------------------------------------------------------- |
| age             | 0,77                | housing (0,69), personal_status (0,67), employment (0,63)  |
| personal_status | 0,71                | age (0,64), housing (0,61), employment (0,61)              |
| foreign_worker  | 0,78                | duration (0,77), property_magnitude (0,67), purpose (0,67) |

- **Facteurs d'environnement** : données allemandes de 1973-1975, montants en DM ; les conditions économiques et les pratiques de crédit ont changé depuis.

## 4. Métriques

### Performance globale (jeu de test, seuil 0,3182)

| ROC AUC | Average precision | Rappel | Précision | F1    | Accuracy | Taux de refus | Coût métier |
| ------- | ----------------- | ------ | --------- | ----- | -------- | ------------- | ----------- |
| 0,809   | 0,646             | 0,883  | 0,421     | 0,570 | 0,600    | 63 %          | 108         |

Matrice de confusion : 67 vrais négatifs, 73 faux positifs, 7 faux négatifs, 53 vrais positifs. Environ la moitié des bons payeurs (73 sur 140, 52 %) sont refusés.

### Par groupe

| Groupe                     | n   | Défaut réel | Refus [IC 95 %] | TPR   | FPR  | Coût/demande |
| -------------------------- | --- | ----------- | --------------- | ----- | ---- | ------------ |
| age <25                    | 39  | 49 %        | 77 % [63 ; 90]  | 95 %  | 60 % | 0,44         |
| age >=25                   | 161 | 25 %        | 60 % [52 ; 67]  | 85 %  | 51 % | 0,57         |
| female div/dep/mar         | 61  | 33 %        | 72 % [60 ; 81]  | 95 %  | 61 % | 0,49         |
| male div/sep (n < 30)      | 9   | 33 %        | 67 % [33 ; 100] | 100 % | 50 % | 0,33         |
| male mar/wid (n < 30)      | 12  | 25 %        | 83 % [57 ; 100] | 67 %  | 89 % | 1,08         |
| male single                | 118 | 29 %        | 56 % [46 ; 65]  | 85 %  | 44 % | 0,53         |
| foreign_worker no (n < 30) | 6   | 17 %        | 50 % [0 ; 100]  | 100 % | 40 % | 0,33         |
| foreign_worker yes         | 194 | 30 %        | 63 % [56 ; 70]  | 88 %  | 53 % | 0,55         |

### Indicateurs d'équité

| Attribut        | Écart de parité | Ratio de parité | Ratio d'acceptation (4/5) | Écart equalized odds |
| --------------- | --------------- | --------------- | ------------------------- | -------------------- |
| age             | 0,173           | 0,775           | 0,572 (< 0,8)             | 0,094                |
| personal_status | 0,274           | 0,671           | 0,378 (< 0,8)             | 0,448                |
| foreign_worker  | 0,134           | 0,789           | 0,732 (< 0,8)             | 0,126                |

## 5. Données d'évaluation

- 200 demandes de test, dont 60 mauvais payeurs (30 %).
- Effectifs par groupe : voir la section 4.
- **Limites** : trois groupes comptent moins de 30 demandes (`male div/sep`, `male mar/wid`, `foreign_worker = no`). Leurs taux ne permettent pas de conclure. L'absence de preuve de disparité n'est pas une preuve d'absence.

## 6. Données d'entraînement

- **Source** : Statlog German Credit (UCI), crédits à la consommation d'une banque allemande, 1973-1975, publiés en 1994.
- **Licence** : CC BY 4.0.
- **Taille** : 800 demandes d'entraînement (versionnées avec DVC).
- **Représentativité** : faible pour une population actuelle ; très peu de non-travailleurs étrangers dans le jeu de test.
- **Qualité des attributs sensibles** : la documentation du jeu corrigé « South German Credit » (UCI 522) signale des erreurs de codage ; le sexe ne peut pas être retrouvé de façon fiable à partir de `personal_status`.

## 7. Analyse quantitative

### Disparités observées

- **age** : les moins de 25 ans sont refusés à 77 % contre 60 %. Leur risque réel est plus élevé (49 % contre 25 %), mais leurs bons payeurs sont aussi plus souvent refusés à tort (FPR 60 % contre 51 %).
- **personal_status** : écarts importants (FPR de 89 % pour `male mar/wid`), mais sur de très petits groupes.
- **foreign_worker** : non concluant (6 personnes dans le groupe `no`).

### Atténuations comparées

| Attribut        | Stratégie                     | Coût (Δ)       | Écart de parité | Ratio d'acceptation | Écart EO | Attribut en prod |
| --------------- | ----------------------------- | -------------- | --------------- | ------------------- | -------- | ---------------- |
| age             | Champion                      | 108            | 0,173           | 0,57                | 0,094    | oui              |
| age             | Sans la colonne               | 111 (+2,8 %)   | 0,154           | 0,60                | 0,094    | non              |
| age             | ThresholdOptimizer (accuracy) | 239 (+121,3 %) | 0,054           | 0,94                | 0,025    | oui              |
| age             | ThresholdOptimizer (coût)     | 114 (+5,6 %)   | 0,083           | 0,80                | 0,012    | oui              |
| age             | ExponentiatedGradient         | 116 (+7,4 %)   | 0,065           | 0,83                | 0,118    | non              |
| personal_status | Champion                      | 108            | 0,274           | 0,38                | 0,448    | oui              |
| personal_status | Sans la colonne               | 119 (+10,2 %)  | 0,172           | 0,49                | 0,389    | non              |
| personal_status | ThresholdOptimizer (accuracy) | 153 (+41,7 %)  | 0,194           | 0,74                | 0,471    | oui              |
| personal_status | ThresholdOptimizer (coût)     | 109 (+0,9 %)   | 0,278           | 0,44                | 0,333    | oui              |
| personal_status | ExponentiatedGradient         | 118 (+9,3 %)   | 0,140           | 0,64                | 0,333    | non              |
| foreign_worker  | Champion                      | 108            | 0,134           | 0,73                | 0,126    | oui              |
| foreign_worker  | Sans la colonne               | 107 (-0,9 %)   | 0,129           | 0,74                | 0,119    | non              |
| foreign_worker  | ThresholdOptimizer (accuracy) | 162 (+50,0 %)  | 0,045           | 0,95                | 0,508    | oui              |
| foreign_worker  | ThresholdOptimizer (coût)     | 106 (-1,9 %)   | 0,124           | 0,75                | 0,119    | oui              |
| foreign_worker  | ExponentiatedGradient         | 110 (+1,9 %)   | 0,144           | 0,71                | 0,141    | non              |

**Décision** : aucune atténuation déployée dans ce prototype. Nous recommandons, avant tout usage réel, un ré-entraînement sous contrainte (in-processing) validé sur davantage de données. Retirer la colonne ne suffit pas à cause des proxies ; un seuil différent par groupe pose un problème juridique de traitement différencié.

### Explicabilité (SHAP, contributions en log-odds)

- **Importance globale** : `checking_status` (0,534), `savings_status` (0,278), `duration` (0,256), `installment_commitment` (0,253), `credit_history` (0,247).
- **Attributs sensibles** : `personal_status` 7e sur 20, `age` 15e, `foreign_worker` 17e.
- **Refus net** (demande 819, P = 0,930) : montant élevé (15 857), compte courant < 0, `personal_status = male div/sep`.
- **Acceptation nette** (demande 160, P = 0,033) : pas de compte courant, `installment_commitment = 1`, pas d'épargne connue.
- **Cas limite** (demande 278, P = 0,317, accordée) : le seul passage à `age < 25` ferait refuser la demande. C'est un traitement différencié direct à justifier ou corriger.

## 8. Considérations éthiques

- **Biais historiques** : le modèle apprend des décisions et des comportements d'une population des années 1970.
- **Discrimination** : directe (les attributs sensibles sont utilisés) et indirecte (proxies).
- **Coût social des erreurs** : un refus à tort prive une personne solvable d'un crédit ; le coût métier (5 contre 1) protège surtout le prêteur et ne mesure pas ce préjudice.

## 9. Mises en garde

- Ne pas interpréter SHAP comme une causalité : il décrit le modèle.
- Ne pas conclure sur les groupes de moins de 30 demandes.
- Avant tout usage réel : données récentes et représentatives, attributs sensibles vérifiés, atténuation validée, examen humain de chaque refus, voie de contestation, analyse d'impact (AIPD) et suivi de l'équité en production.

## 10. Sécurité de la chaîne

- **Trivy 0.75.0** (HIGH / CRITICAL) :

| Image                    | Système | Paquets Python | Total  |
| ------------------------ | ------- | -------------- | ------ |
| `scoring-api:1.0.0`      | 66 / 0  | 0 / 0          | 66 / 0 |
| `scoring-api:distroless` | 21 / 0  | 1 / 0          | 22 / 0 |

Sur l'image d'origine, 12 des 66 vulnérabilités avaient un correctif disponible.

CVE-2025-47273 (`setuptools` 70.3.0, inventorié dans le code embarqué par `pip`) : plus signalée après le retrait de `pip` de l'environnement de l'application.

- **Image durcie** : Python 3.12.16, utilisateur non-root (65532), sans shell.
- **ModelScan** : 1 problème CRITICAL détecté sur le pickle piégé de démonstration. « No issues » sur l'ONNX, format que ModelScan n'analyse pas ; l'ONNX est un graphe déclaratif.
- **RBAC et secrets** : prévus aux étapes 7 et 8 du lab (ServiceAccount minimal `scoring-sa`, External Secrets Operator), pas encore appliqués à la date de cette version.

## 11. Cadre réglementaire

- **AI Act** (règlement (UE) 2024/1689, annexe III, point 5 b) : utilisé pour de vraies décisions, ce système d'évaluation de la solvabilité serait **à haut risque**. Les obligations correspondantes s'appliquent à partir du 2 décembre 2027 (règlement (UE) 2026/1744).
- **RGPD, article 22** : encadre les décisions fondées exclusivement sur un traitement automatisé (intervention humaine, droit de contester). Voir aussi CJUE C-634/21 (SCHUFA).
- Détail : `reports/compliance-ai-act.md`.

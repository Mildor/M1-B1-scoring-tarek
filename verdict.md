# Verdict — Modèle de scoring Pyrenex Crédit v2

> Document destiné à Sophie Léger (Lead Data, Pyrenex Crédit).
> 1 page max.

## Contexte

Refondre le modèle de scoring crédit `pyrenex_risk` (baseline de 2017) sur des données actualisées afin d'améliorer la détection des défauts de paiement (`Charged Off`) tout en documentant la démarche expérimentale et les risques métier.

## Démarche

Entraînement sur le jeu Lending Club (`lending_club_train.csv`, 24 000 dossiers) découpé en 80 % entraînement / 20 % test interne stratifié (`random_state=42`), avec un pipeline sans fuite de données (`SimpleImputer`, `StandardScaler`, `OneHotEncoder`). Deux configurations de `RandomForestClassifier` (`default` et `balanced`) ont été comparées face à une baseline triviale (`DummyClassifier`) sur le F1 macro et le ROC-AUC internes avant une évaluation unique sur le holdout externe (6 000 dossiers).

## Verdict chiffré — capacité de tri

*(Note : les périmètres d'évaluation de 2017 et du holdout actuel diffèrent ; la comparaison ci-dessous est donc indicative).*

| Métrique | baseline 2017 (test 2017, chiffres de son README) | v2 (holdout) | Variation |
|---|---|---|---|
| F1 macro | 0.5018 | **0.6093** | +0.1075 pt |
| ROC-AUC | 0.7296 | **0.7363** | +0.0067 pt |
| Rappel défaut | 0.05 (5,0 %) | **0.6364** (63,6 %) | **+58,6 pts** |
| Précision défaut | 0.61 (61,0 %) | **0.3256** (32,6 %) | -28,4 pts |

**Configuration retenue** : `RandomForestClassifier(n_estimators=200, max_depth=10, min_samples_leaf=10, class_weight="balanced", random_state=42)`

**Seuil de décision utilisé** : `0.5` (seuil par défaut ; l'ajustement fin du seuil sera traité au challenge seuil de M1-B2).

## Trade-off explicité au métier

Sur les 6 000 dossiers du holdout (dont 1 103 défauts réels), le modèle v2 intercepte **702 défauts** (63,6 %) et n'en laisse passer que **401**, protégeant efficacement Pyrenex Crédit contre les pertes en capital. En contrepartie, cette sensibilité accrue génère **1 454 fausses alertes** (bons payeurs classés à risque), soit environ **2,1 fausses alertes par défaut rattrapé** (`1454 / 702`). Ces dossiers signalés devront faire l'objet d'une revue manuelle par les analystes crédit plutôt que d'un refus automatique brutal afin de ne pas perdre de bons clients.

## Précautions avant mise en production

- Vérifier que le **schéma d'entrée** en production correspond exactement au schéma d'entraînement (cf. `pyrenex_risk_v2.json` → `feature_columns`).
- **Arbitrer le seuil de décision** avec l'équipe métier : cet arbitrage **reste à faire** (le modèle utilise actuellement le seuil standard de `0.5`, à recalibrer selon le ratio coût d'un impayé vs manque à gagner d'un refus dans M1-B2).
- Mettre en place un **monitoring** dès le déploiement pour suivre la dérive des données et le taux d'alerte (cf. M5/M6).
- Surveiller les **variables sensibles** identifiées (`fico_range_low`, `annual_inc`, `emp_length`, `home_ownership`) afin d'auditer et prévenir tout biais discriminatoire (*disparate impact*, cf. M2/M7).

## Recommandation

✅ **Remplacer Pyrenex-risk-v1** par v2 : sur des données inédites (holdout), v2 maintient une excellente capacité de classement (`ROC-AUC = 0.7363`) sans surapprentissage tout en faisant progresser le `F1 macro` à `0.6093` (+10,8 points indicatifs vs 2017) et en interceptant près de deux tiers des défauts de paiement (`63,6 %`).

---

*Signé : Tarek Bernoussi, FastIA, le 2026-12-01*

---

## Seuil

> À remplir au challenge seuil de M1-B2 (tâche 8, énoncé dans le README du
> repo M1-B2) : 5 lignes. Seuil retenu et pourquoi (coût 5:1), ce qu'il coûte
> en refus, ce qu'a donné le holdout, ce que l'accuracy cache ici.
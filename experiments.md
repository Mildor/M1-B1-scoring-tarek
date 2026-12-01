# Expériences — M1-B1 Pyrenex Crédit (Lending Club)

> Trace tes runs au fur et à mesure. Format : un bloc par run, avec
> configuration, hyperparamètres, F1 macro et ROC-AUC sur le **test interne
> uniquement** (ce que `train.py` affiche), verdict d'une ligne (la date est
> facultative).
> Commit à chaque run final (pas à chaque essai jetable).
>
> ⚠️ **Règle d'or — comparabilité.** Aucun score holdout dans les blocs `exp_NNN` ; la section finale « holdout » de `experiments.md` est remplie une seule fois, en tâche 5. Cf. mini-cours 04.

---

## exp_001 — RF par défaut

- **Date** (facultative) : 2026-12-01 11:00
- **Configuration** : default
- **Hyperparamètres** : tous par défaut, `n_jobs=-1`, `random_state=42`
- **Test interne** :
  - F1 macro : 0.5160
  - ROC-AUC : 0.7193
- **Verdict** : Bat la baseline triviale (`DummyClassifier`), mais le F1 macro reste faible à cause du déséquilibre des classes (les défauts sont sous-détectés).
---

## exp_002 — RF balanced

- **Date** (facultative) : 2026-12-01 11:00
- **Configuration** : balanced
- **Hyperparamètres** : `n_estimators=200`, `max_depth=10`, `min_samples_leaf=10`, `class_weight="balanced"`, `n_jobs=-1`, `random_state=42`
- **Test interne** :
  - F1 macro : 0.6174
  - ROC-AUC : 0.744
- **Verdict** : **Modèle retenu.** Gain de +10 points sur le F1 macro et meilleure discrimination (ROC-AUC) grâce au rééquilibrage des classes et au bridage de la profondeur.
---

## exp_003 — (TODO — ta variante ou mission étoile ⭐ si tu y vas)

- ...

---

## 🏁 Évaluation finale sur holdout (modèle retenu)

> **À remplir une seule fois**, à la tâche 5 du brief, avec la sortie de
> l'appel unique `python src/evaluate.py --update-meta`, **après** avoir
> choisi et promu ton modèle retenu parmi les `exp_NNN` ci-dessus.
> Copie toute la sortie console de cette commande dans la section « holdout » de `experiments.md` : tu ne la relanceras pas, et c'est là que se trouvent la précision de la classe défaut et le rapport de classification.

### Sortie console complète de `python src/evaluate.py --update-meta`

```text
{
  "f1_macro": 0.6093,
  "f1_default": 0.4308,
  "roc_auc": 0.7363,
  "confusion_matrix": [
    [
      3443,
      1454
    ],
    [
      401,
      702
    ]
  ],
  "classification_report": {
    "Remboursé": {
      "precision": 0.895681581685744,
      "recall": 0.703083520522769,
      "f1-score": 0.7877817183388628,
      "support": 4897.0
    },
    "Défaut": {
      "precision": 0.32560296846011133,
      "recall": 0.6364460562103355,
      "f1-score": 0.43080699601104633,
      "support": 1103.0
    },
    "accuracy": 0.6908333333333333,
    "macro avg": {
      "precision": 0.6106422750729277,
      "recall": 0.6697647883665523,
      "f1-score": 0.6092943571749545,
      "support": 6000.0
    },
    "weighted avg": {
      "precision": 0.7908821299544319,
      "recall": 0.6908333333333333,
      "f1-score": 0.7221578652175992,
      "support": 6000.0
    }
  }
}

Updated models/pyrenex_risk_v2.json with metrics_holdout.
```

- **Date** : 2026-12-01 11:18
- **Expérience retenue** : exp_002
- **Modèle persisté** : `models/pyrenex_risk_v2.joblib`
- **Données holdout** : `data/lending_club_holdout.csv` (sha256 d2da093bee40024b196e73a0d2d763193782f947e3d60552a3d7bbad0bd944e3, n=6000)
- **Métriques** :
  - F1 macro : 0.6093
  - F1 défaut : 0.4308
  - ROC-AUC : 0.7363
  - Recall défaut : 0.6364 (63,6 %)
- **Matrice de confusion** :

|  | Pred Fully Paid | Pred Charged Off |
|---|---|---|
| **Vrai Fully Paid** | 3443 | 1454 |
| **Vrai Charged Off** | 401 | 702 |

- **Comparaison baseline 2017** : (cf. `verdict.md`)
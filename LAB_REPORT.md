# AI53 Phase 2 lab report

At each milestone, copy the observed results under **Checkpoint**, then answer the matching **Question** from the Lab Guide.

## Milestone 1 · Inspect the model handoff

### Checkpoint 1 · Evidence

- GitHub repository URL: https://github.com/diarrathiamm/ai53-leaf-phase2
- Expected model version: `phase1-reference-v1`
- Three class labels: `angular_leaf_spot`, `bean_rust`, `healthy`
- First pushed commit SHA: `e60d46c8da762fe56615abb33a5c3df66099a397`

### Question 1 · Explanation

Answer: The model version identifies the supplied trained model used by the API. The Git SHA identifies the exact snapshot of project files saved in the first commit.

## Milestone 2 · Serve predictions with FastAPI

### Checkpoint 2 · Evidence

- Final API test count after TODO 1: 7 passed
- Browser prediction JSON for `data/current/leaf-01.jpg`:
  `{"label":"angular_leaf_spot","confidence":0.5016346573829651,"model_version":"phase1-reference-v1"}`

### Question 2 · Explanation

Answer: `/health` indique que le service répond. `/ready` vérifie en plus que le modèle est chargé et renvoie sa version. La version dans chaque prédiction permet de savoir quel modèle a produit le résultat.

## Milestone 3 · Run tests and build in GitHub Actions

### Checkpoint 3 · Evidence

Local branch: main
Local commit SHA: 52695a6bf5bd9315fc41e578546ca38f55234887
Local API test count: 7 passed
Actions run source: main
Actions run URL: https://github.com/diarrathiamm/ai53-leaf-phase2/actions/runs/48062494971
tests job status: PASS
docker-build job status: PASS
Container smoke result: PASS /ready, PASS /health, PASS /predict ; model_version=phase1-reference-v1

For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

Answer:Le job tests exécute les 7 tests de l’API. Le job docker-build dépend de sa réussite grâce à needs: tests : il construit ensuite l’image, démarre le conteneur et vérifie /ready, /health et /predict. Les deux jobs ont réussi sur le commit fusionné dans main, ce qui confirme que cette version passe les contrôles CI.

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode (`RENDER` or `LOCAL`): LOCAL
- Target URL: http://127.0.0.1:8000
- Tested commit SHA: 52695a6bf5bd9315fc41e578546ca38f55234887
- Expected model version from Checkpoint 1: phase1-reference-v1
- Observed model version from `/ready` (`UNAVAILABLE` if it returned none): phase1-reference-v1
- Smoke check result (`PASS` or `FAIL`): PASS — `/ready`, `/health` et `/predict`
- First error, if any: Aucun
- Earlier Render attempt, if switching to local (URL if available and reason for switching): Aucun — staging local choisi directement.

### Question 4 · Explanation

Answer: `/health` confirme que le service répond, mais ne garantit pas que le bon modèle est chargé. Je vérifie donc la version renvoyée par `/ready` et `/predict`. Si elle diffère de `phase1-reference-v1`, je ne valide pas cette livraison et je vérifie le modèle et le commit déployés.
## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` | 0.4724440528104574 | 0.47574189751633994 | K-S p_value | 0.8079631540901643 | 0.05 | NO DRIFT |
| `SHIFTED` | 0.4724440528104574 | 0.16466240836601304 | K-S p_value | 1.6911233892144742e-17 | 0.05 | DRIFT |

- Final full test count: 9 passed

### Question 5 · Explanation

Answer: Le lot CURRENT a une luminosité moyenne proche de la référence et sa p-value (0.808) dépasse le seuil de 0.05 : aucune dérive n’est détectée. Le lot SHIFTED est nettement plus sombre et sa p-value (1.69 × 10⁻¹⁷) est inférieure au seuil : une dérive est détectée. Cela signale un changement des images reçues, mais ne permet pas à lui seul de conclure que la précision du modèle a baissé ; il faudrait des étiquettes réelles pour la mesurer.

### Team decision

Pour CURRENT, nous choisissons MONITOR : aucune dérive de luminosité n’est détectée (p-value = 0.8079631540901643 > 0.05). Nous continuerons à contrôler les prochains lots.

Pour SHIFTED, nous choisissons REPAIR : la luminosité moyenne chute de 0.4724440528104574 à 0.16466240836601304 et une dérive est détectée (p-value = 1.6911233892144742e-17). Un éclairage insuffisant pourrait expliquer ce changement. Nous vérifierons les conditions de prise de vue et corrigerons l’éclairage avant de recueillir un nouveau lot.

Si des images récemment étiquetées montrent encore une baisse de précision après cette correction, nous comparerons en staging le modèle actuel et l’autre version sur les mêmes images. Nous vérifierons leur précision, leur version via `/ready` et `/predict`, et les tests de l’API. Nous changerons de version si l’autre modèle est meilleur ; sinon, nous envisagerons un réentraînement avec les nouvelles données étiquetées.

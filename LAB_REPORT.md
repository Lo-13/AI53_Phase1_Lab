AI53 - Lab report
## Milestone 0 - Audit the starter before changing it
| # | Fichier / réglage | Problème | Correction |
|---|---|---|---|
| 1 | `pyproject.toml` | Les versions des paquets sont en intervalles (`torch>=2.10,<2.12`), elles peuvent changer d'une installation à l'autre | Utiliser `uv.lock` et toujours `--locked` |
| 2 | `params.yaml` : `device: "auto"` | Le matériel utilisé (CPU ou GPU) change selon la machine et n'est pas enregistré | Enregistrer le device dans MLflow et le manifeste |
| 3 | `params.yaml` : `selection.run_id: ""` | Aucun modèle sélectionné pour le test final | Renseigner le Run ID après la comparaison |
| 4 | `.gitignore` : `data/raw/`, `models/*.pt` | Les données et le modèle ne sont versionnés nulle part | Utiliser DVC (`dvc add data/raw`) |
| 5 | `.gitignore` : `mlflow.db`, `mlartifacts/` | L'historique des runs reste en local et peut être perdu | Enregistrer le commit et le manifeste dans chaque run, sauvegarder ces fichiers |
| 6 | `src/reproducibility.py` | Les graines aléatoires ne sont pas fixées (3 tests échouent) | Fixer Python, NumPy, PyTorch, DataLoader et workers |
| 7 | `src/validate_data.py` | Aucune vérification des données (7 tests échouent) | Implémenter `validate_dataset()` |
| 8 | Pas de `dvc.yaml` | Aucun pipeline, on ne sait pas quelles étapes relancer | Créer les 4 étapes : validate, prepare, train, evaluate |
| 9 | `src/provenance.py` | Le manifeste du run n'est pas implémenté (1 test échoue) | Implémenter `build_run_manifest` |
| 10 | `src/train.py` | Le suivi MLflow est incomplet | Logger paramètres, métriques, artefacts et modèle |

### Engineering checkpoint 1

Dans notre situation le`model.pt` qui fonctionne prove seulement que l'entraînement est fini. Il ne donne pas les details, pas quel code, quelles données, quels paramètres, quelle graine ni avec quelles versions de logiciels ils l'ont produit. Sans ça, on ne peut pas refaire l'expérience ni obtenir le même résultat, cela est donc mauvais si on veut faire une vrai experience.

## Milestone 1 - Make training repeatable

what pyproject.toml, uv.lock and .venv/ are for:

- `pyproject.toml` rassemble tout ce qui est necessaire pour faire tourner le projet avec les versions tolérés pour les paquets
- `uv.lock` permet que tout le monde ait le même environnement.
- `.venv/` : l'environnement Python du projet

Engineering checkpoint 2 : non car cela peut toujours varier en fonction des versions etc cependant si on repete dans les meme conditions d'environement c'est bon


## Milestone 2 - Extract and track the images
Engineering checkpoint 3 
Remote git sauvegarde le code qui permet de faire donctionner
DVC quand à lui stocke les vrais images dans un autre dossier

# TP 01 - Demarrer DVC

Objectif : versionner un jeu de donnees avec DVC, configurer un stockage distant local (`myremote`), pousser/recuperer les donnees, et basculer entre deux versions (V1 et V2).

## Utilisation sous Windows PowerShell

```powershell
$env:PATH = "$(Join-Path $PWD 'venv\Scripts');$env:PATH"
dvc status
dvc pull
git log --oneline
```

Pour recreer l'environnement :

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Deroulement realise

1. Initialisation de Git, DVC et `venv/`.
2. Recuperation de `data/data.xml` (14,45 Mo) via `dvc get` et suivi avec `dvc add data/data.xml`.
3. Configuration du remote local `myremote` (`../dvcstore`) et `dvc push` / `dvc pull`.
4. Simulation d'une mise a jour locale (doublement de `data/data.xml` -> 28,89 Mo), `dvc add`, commit Git et `dvc push`.
5. Retour a la V1 (`git checkout HEAD~1 data/data.xml.dvc` + `dvc checkout`) puis restauration de la V2.

## Preuves

Les sorties des commandes sont enregistrees dans `evidence/`.

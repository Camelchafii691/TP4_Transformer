# TP4 — Architecture Transformer

Le notebook couvre la prévision d’une série sinus avec RNN, LSTM et Transformer, les exemples GPT-2 et BERT, puis les exercices EnergyTransformer, MiniGPT et MiniBERT. Les résultats des expériences figurent dans le notebook.

## Exécution dans VS Code

1. Avec `uv` installé, lancer `uv sync --locked` à la racine du dépôt.
2. Télécharger et décompresser le jeu de données [Individual Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption).
3. Placer `household_power_consumption.txt` à côté du notebook et de `corpus.txt`.
4. Ouvrir `TP4_Transformer.ipynb` dans VS Code avec l’extension Jupyter, sélectionner le noyau `.venv/bin/python` et exécuter les cellules dans l’ordre.

Une connexion Internet est nécessaire au premier téléchargement des poids GPT-2 et BERT.

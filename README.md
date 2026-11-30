# Activité Pratique N°4 — Architecture Transformer

Notebook : `architecture_transformer.ipynb` (notebook du cours, exécuté et complété).

## Première partie

| Modèle | Tâche | Résultat |
|---|---|---|
| RNN | prédire la valeur suivante de y = sin(x) à partir de 10 valeurs | MSE test 2,8 × 10⁻⁵ |
| LSTM | idem | MSE test 3 × 10⁻⁶ |
| Transformer (encodeur) | idem | MSE test 6 × 10⁻⁶ |
| GPT-2 (préentraîné) | prédire la suite d'un texte | génération autorégressive |
| BERT multilingue (préentraîné) | prédire un mot masqué | « capitale » à 43 % |

## Deuxième partie — exercices

| Exercice | Contenu | Résultat |
|---|---|---|
| 1. EnergyTransformer | consommation électrique horaire (UCI), 24 h → heure suivante | MAE 0,336 kW et RMSE 0,493 kW, contre 0,389 / 0,588 pour la persistance et 0,513 / 0,764 pour la référence journalière |
| 2. Mini-GPT | Transformer causal par caractères, entraîné sur `corpus.txt` | masque causal vérifié, générations à T = 0,5 / 1,0 / 1,5, arrêt précoce |
| 3. Mini-BERT | modèle de langage masqué (15 % ; 80/10/10) sur un corpus de phrases | exactitude 87 % sur les tokens masqués, masque de padding vérifié |

Les réponses aux questions de réflexion sont rédigées sous chaque exercice.

## Exécution

```bash
uv sync
# Données : décompresser individual+household+electric+power+consumption.zip dans data/
uv run jupyter lab
```

GPT-2 et `bert-base-multilingual-cased` sont téléchargés depuis Hugging Face au premier lancement.

# TP 05 · DDPM

[Ouvrir le notebook exécuté](05_DDPM.ipynb)

Les sorties enregistrées proviennent d’une exécution sur NVIDIA RTX A3000 Laptop GPU (12 Go) avec PyTorch et CUDA. Les résultats dépendent de la graine et de la durée d’entraînement.

## Reproduire les résultats

1. Ouvrir le dossier dans Jupyter ou VS Code avec un noyau Python 3.11 et un GPU NVIDIA compatible CUDA.
2. Exécuter [la préparation des bibliothèques](00_Bibliotheques_GPU.ipynb) puis redémarrer le noyau si nécessaire.
3. Exécuter les cellules du TP dans l’ordre. Les données et les poids sont conservés localement.

La dernière cellule écrit le fichier de poids `ddpm.pt` utilisé au TP 06.

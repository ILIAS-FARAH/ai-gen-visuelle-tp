# TP 08 · Diffusion3D GAN3D

[Ouvrir le notebook exécuté](08_Diffusion3D_GAN3D.ipynb)

Les sorties enregistrées proviennent d’une exécution sur NVIDIA RTX A3000 Laptop GPU (12 Go) avec PyTorch et CUDA. Les résultats dépendent de la graine et de la durée d’entraînement.

## Reproduire les résultats

1. Ouvrir le dossier dans Jupyter ou VS Code avec un noyau Python 3.11 et un GPU NVIDIA compatible CUDA.
2. Exécuter [la préparation des bibliothèques](00_Bibliotheques_GPU.ipynb) puis redémarrer le noyau si nécessaire.
3. Exécuter les cellules du TP dans l’ordre. Les données et les poids sont conservés localement.

Les données ModelNet10 sont téléchargées à la première exécution. Les distances de Chamfer sont estimées sur des sous-échantillons.

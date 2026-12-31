# Petit Bac

Petit Bac multijoueur : on scanne un QR code et tout le monde joue la même partie, sans compte ni installation.

Tout le jeu tient dans `index.html`. Pour y jouer, il suffit de publier ce fichier (GitHub Pages, par exemple).

Les téléphones communiquent par un relais MQTT public : n'y écrivez rien de personnel.

L'orthographe est vérifiée avec le dictionnaire français de Dicollecte / Grammalecte (paquet npm `dictionary-fr`), sous licence [MPL 2.0](https://www.mozilla.org/MPL/2.0/).

Le code lisible se trouve à la fin de `index.html` ; les bibliothèques et la liste de mots sont intégrées au fichier.

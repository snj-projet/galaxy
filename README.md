# Galaxy

Un lecteur Spotify léger pour Windows et Linux, au style galaxie.

### [Télécharger pour Windows](../../releases/latest/download/Galaxy.exe)
### [Télécharger pour Linux](../../releases/latest/download/Galaxy-linux)

Il faut un compte **Spotify Premium**, et Windows 10 ou 11 (64 bits) ou un Linux récent (64 bits, par exemple Ubuntu 24.04, Mint 22, Debian 13 ou Fedora 40).

## Installation sous Windows

Compte environ 5 minutes, à faire une seule fois.

1. Mets `Galaxy.exe` dans un dossier à toi, par exemple `Documents\Galaxy`, puis lance-le.
2. Windows peut afficher « Windows a protégé votre ordinateur », car l'appli n'est pas signée. Si tu as téléchargé Galaxy depuis cette page, clique sur **Informations complémentaires**, puis **Exécuter quand même**.
3. Suis les 4 étapes à l'écran : le moteur audio, ta clé Spotify, ton compte, puis ta bibliothèque.

Ta clé Spotify est personnelle : ne l'envoie à personne, même à un ami.

## Installation sous Linux

1. Mets `Galaxy-linux` dans un dossier à toi, par exemple `~/Applications`.
2. Rends-le exécutable : clic droit, Propriétés, « Exécutable comme un programme ». Ou dans un terminal : `chmod +x Galaxy-linux`.
3. Lance-le et suis les mêmes 4 étapes. Il s'ajoute tout seul au menu des applications.

Bon à savoir :
- Sous GNOME sans zone de notification (Fedora, Debian), il faut l'extension AppIndicator pour avoir l'icône près de l'horloge. Sans elle, fermer la fenêtre quitte Galaxy. Ubuntu, KDE, Mint et Xfce l'ont déjà.
- Sous Wayland, Galaxy passe par XWayland, présent par défaut presque partout.

## Ce que Galaxy fait

- Lecture, recherche, playlists et titres likés
- Paroles qui suivent la musique
- Mini-lecteur : une petite fenêtre où tu choisis ce qui s'affiche, et qui laisse passer les clics quand tu joues
- Icône près de l'horloge : fermer la fenêtre garde la musique, clic droit puis Quitter pour l'arrêter
- Lancement au démarrage du PC, si tu l'actives dans les paramètres
- Jam : écouter à plusieurs en même temps, avec une liste d'amis
- Interface à personnaliser : couleurs, fond, logo

## Mises à jour

Galaxy regarde au démarrage si une nouvelle version existe sur cette page et te propose de l'installer. Tes réglages sont gardés.

## Vie privée

- Tes clés et tes réglages restent sur ton PC. Sous Linux, ils sont dans `~/.local/share/galaxy`, lisible par toi seul.
- Les paroles viennent de [LRCLIB](https://lrclib.net), qui reçoit le titre écouté quand l'onglet Paroles est ouvert ou que le mini-lecteur affiche les paroles.
- Le jam passe par un tunnel Cloudflare, et la liste d'amis par [ntfy.sh](https://ntfy.sh) avec des messages chiffrés.
- La recherche de mise à jour contacte GitHub à chaque démarrage.

Projet personnel, sans lien avec Spotify AB.

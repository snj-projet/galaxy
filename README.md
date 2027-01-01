# Galaxy

Un lecteur Spotify léger pour Windows et Linux, au style galaxie.

### [Télécharger pour Windows](../../releases/latest/download/Galaxy.exe)
### [Télécharger pour Linux](../../releases/latest/download/Galaxy-linux)

Il marche avec Spotify Premium et Spotify gratuit. Il faut Windows 10 ou 11 (64 bits) ou un Linux récent (64 bits, par exemple Ubuntu 24.04, Mint 22, Debian 13 ou Fedora 40).

## Premium ou gratuit ?

- **Premium** : la musique sort de Galaxy, l'appli Spotify peut rester fermée. Recherche, playlists et jam compris.
- **Gratuit** : choisis « J'ai le Spotify gratuit » au premier lancement, rien d'autre à installer. Ta musique joue dans l'appli Spotify ou dans ton navigateur, qui doit rester ouvert. Galaxy la suit et affiche le titre, la pochette, les paroles et le mini-lecteur, avec pause, suivant et précédent. Le jam marche aussi : si tu en rejoins un, tu ouvres chaque titre dans Spotify avec un bouton, et tu peux passer ta musique à tout le monde.

## Installation sous Windows

Compte environ 5 minutes avec Premium, à faire une seule fois. Avec le gratuit, c'est immédiat.

1. Mets `Galaxy.exe` dans un dossier à toi, par exemple `Documents\Galaxy`, puis lance-le.
2. Windows peut afficher « Windows a protégé votre ordinateur », car l'appli n'est pas signée. Si tu as téléchargé Galaxy depuis cette page, clique sur **Informations complémentaires**, puis **Exécuter quand même**.
3. Avec Premium, suis les 4 étapes à l'écran : le moteur audio, ta clé Spotify, ton compte, puis ta bibliothèque.

Ta clé Spotify est personnelle : ne l'envoie à personne, même à un ami.

## Installation sous Linux

1. Mets `Galaxy-linux` dans un dossier à toi, par exemple `~/Applications`.
2. Rends-le exécutable : clic droit, Propriétés, « Exécutable comme un programme ». Ou dans un terminal : `chmod +x Galaxy-linux`.
3. Lance-le et suis les mêmes étapes. Il s'ajoute tout seul au menu des applications.

Bon à savoir :
- Sous GNOME sans zone de notification (Fedora, Debian), il faut l'extension AppIndicator pour avoir l'icône près de l'horloge. Sans elle, fermer la fenêtre quitte Galaxy. Ubuntu, KDE, Mint et Xfce l'ont déjà.
- Sous Wayland, Galaxy passe par XWayland, présent par défaut presque partout.

## Ce que Galaxy fait

- Lecture, recherche, playlists et titres likés (Premium)
- Paroles qui suivent la musique
- Mini-lecteur : une petite fenêtre où tu choisis ce qui s'affiche, et qui laisse passer les clics quand tu joues
- Icône près de l'horloge : fermer la fenêtre garde la musique, clic droit puis Quitter pour l'arrêter
- Lancement au démarrage du PC, si tu l'actives dans les paramètres
- Jam : écouter à plusieurs en même temps, chacun peut mettre sa musique, avec une liste d'amis, Premium et gratuit mélangés
- Interface à personnaliser : couleurs, fond, logo

## Mises à jour

Galaxy regarde au démarrage si une nouvelle version existe sur cette page et te propose de l'installer. Tes réglages sont gardés.

## Vie privée

- Tes clés et tes réglages restent sur ton PC. Sous Linux, ils sont dans `~/.local/share/galaxy`, lisible par toi seul.
- Les paroles viennent de [LRCLIB](https://lrclib.net), qui reçoit le titre écouté quand les paroles sont affichées.
- Avec Spotify gratuit, Galaxy lit sur ton PC le titre annoncé par l'appli ou le navigateur. Il ne se connecte pas à ton compte.
- Le jam passe par un tunnel Cloudflare, et la liste d'amis par [ntfy.sh](https://ntfy.sh) avec des messages chiffrés.
- La recherche de mise à jour contacte GitHub à chaque démarrage.

Projet personnel, sans lien avec Spotify AB.

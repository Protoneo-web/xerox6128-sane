# Pilote SANE USB pour Xerox Phaser 6128MFP

[Télécharger les paquets dans les versions GitHub](https://github.com/Protoneo-web/xerox6128-sane/releases)

Version des paquets : **1.1.0-1**. Modèle : **Xerox Phaser 6128MFP / 6128MFP-N** ; identifiant USB : **`0924:3d63`** ; backend SANE : **`xerox6128`**.

Numérisation sur vitre et via le chargeur automatique **Lettre, recto**, en couleur ou en niveaux de gris, à **200 ou 300 ppp**. Le pilote fonctionne sous Linux sans Windows.

## Installation

Téléchargez le paquet adapté à votre distribution dans les fichiers de cette version, puis ouvrez un terminal dans le dossier de téléchargement.

**Ubuntu / Debian — amd64**

```sh
sudo apt install ./xerox6128-sane_1.1.0-1_amd64.deb
```

**Fedora — x86_64**

```sh
sudo dnf install ./xerox6128-sane-1.1.0-1.x86_64.rpm
```

Débranchez et rebranchez le câble USB pour appliquer la règle `udev`. Gardez la Xerox détachée de toute machine virtuelle. Vérifiez la détection **sans `sudo`** :

```sh
scanimage -L
```

Utilisez le nom exact renvoyé par SANE. Exemple pour une numérisation sur vitre :

```sh
scanimage -d xerox6128:usb:003:002 --mode Color --resolution 300 --format=png > scan.png
```

Dans le Numériseur de documents, sélectionnez la Xerox, puis **Automatic Document Feeder** pour le chargeur. La vitre est la source par défaut.

## Vérification

Téléchargez aussi `SHA256SUMS` et lancez `sha256sum --ignore-missing -c SHA256SUMS` dans le même dossier. Les deux paquets extraits ont été vérifiés sur Ubuntu : chargement du backend SANE, détection USB de la Xerox et sélection du chargeur. Le RPM n’a pas été testé sur un système Fedora.

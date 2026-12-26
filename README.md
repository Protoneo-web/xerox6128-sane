# Pilote SANE USB pour Xerox Phaser 6128MFP

[Télécharger les paquets dans les versions GitHub](https://github.com/Protoneo-web/xerox6128-sane/releases/latest)

Pilote SANE USB pour **Xerox Phaser 6128MFP / 6128MFP-N** (`0924:3d63`). Backend SANE : `xerox6128`.

### Nouveautés depuis la version 1.1.0-1

- Sélection d’une zone sur la vitre : lancez l’aperçu dans **XSane**, tracez un rectangle, puis numérisez. L’image finale contient uniquement cette zone. La Xerox lit encore toute la vitre avant le recadrage.
- Correction de l’inversion des canaux rouge et bleu.
- Résolutions **200, 300, 600 et 1 200 ppp**, en couleur ou en niveaux de gris, sur la vitre et avec le chargeur automatique (**Lettre, recto, pleine page**).

### Installation ou mise à jour

Téléchargez le paquet correspondant à votre distribution, puis ouvrez un terminal dans le dossier de téléchargement.

**Ubuntu / Debian — amd64**

```sh
sudo apt install ./xerox6128-sane_1.3.0-1_amd64.deb
```

**Fedora — x86_64**

```sh
sudo dnf install ./xerox6128-sane-1.3.0-1.x86_64.rpm
```

Débranchez puis rebranchez le câble USB et vérifiez la détection avec `scanimage -L`, sans `sudo`. Si XSane était ouvert pendant la mise à jour, fermez-le puis rouvrez-le.

Pour vérifier le téléchargement, placez aussi `SHA256SUMS` dans le même dossier et exécutez `sha256sum --ignore-missing -c SHA256SUMS`.

Le recadrage dans XSane a été testé sur la Xerox sous Ubuntu. Le backend et l’auxiliaire extraits du RPM ont été vérifiés sous Ubuntu ; le RPM n’a pas été testé sur Fedora.

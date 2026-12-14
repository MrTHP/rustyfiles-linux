# RustyFiles — édition Linux

Installateur tout-en-un du gestionnaire de fichiers **RustyFiles** pour Linux
(onglets, volets doubles, archives ouvertes comme des dossiers, aperçus,
corbeille, annuler/rétablir, étiquettes, recherche, Ferry…).

> RustyFiles original (Windows / macOS) : [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) — MIT.
> Cette édition Linux réutilise ses cœurs Rust (`rf-core`, `rf-archive`, `rf-nearby`)
> et fournit l'interface et la couche système Linux.

![Aperçu](screenshot.png)

## ⬇️ Télécharger

**[rustyfiles-linux-install.zip](https://github.com/MrTHP/rustyfiles-linux/releases/latest/download/rustyfiles-linux-install.zip)** (9,3 Mo)

ou depuis la page [Releases](https://github.com/MrTHP/rustyfiles-linux/releases).

## Installer (30 secondes, aucun mot de passe)

1. **Dézippez** l'archive où vous voulez (Téléchargements, Bureau…).
2. **Double-cliquez sur `Installer-RustyFiles.desktop`**
   → Dolphin/GNOME Files demande *« Que faire de ce fichier ? »* → **Lancer**.
   *(Variante : clic droit sur `install.sh` → Exécuter, ou `./install.sh` dans un terminal.)*
3. Le terminal affiche **« ✓ RustyFiles est installé »** → Entrée pour fermer.

Puis lancez **RustyFiles** depuis le menu des applications, ou tapez `rustyfiles`
dans un terminal. Tout est installé **pour votre utilisateur uniquement** :

| Élément | Emplacement |
|---|---|
| Binaire | `~/.local/opt/rustyfiles-linux/rustyfiles` |
| Lien terminal | `~/.local/bin/rustyfiles` |
| Menu | `~/.local/share/applications/rustyfiles.desktop` |
| Icônes | `~/.local/share/icons/hicolor/{scalable,256x256}/apps/rustyfiles.*` |

### Optionnel : gestionnaire de fichiers par défaut

```sh
xdg-mime default rustyfiles.desktop inode/directory
```

### Désinstaller

Double-cliquez sur `uninstall.sh` (ou `./uninstall.sh`) : tout est retiré et
Dolphin/Nautilus reprend la main.

## Compatibilité

PC Linux **x86_64**, aucun logiciel à installer au préalable : le binaire est
autonome (dépend seulement de la bibliothèque C du système ; Wayland et X11 sont
chargés à l'exécution). Testé sur **Bazzite (KDE, Fedora Atomic)** ; fonctionne
aussi sur Fedora, Ubuntu, Arch, Debian… avec KDE, GNOME, XFCE.

## Fonctionnalités

Onglets (glisser-déposer), volets doubles, 4 vues (Détails/Liste/Grille/Colonnes),
groupement, tri, colonne Git, archives zip/7z/rar/tar/iso comme dossiers (+ édition
et mots de passe), DirectLook (Espace), palette de commandes (Ctrl+Maj+P),
recherche rapide (Alt+Espace), aperçu avec hash et étiquettes de couleur,
corbeille freedesktop, annuler/rétablir, renommage en masse, étagère, treemap
d'utilisation du disque, connexion SMB/FTP/SFTP (GVFS), thème clair/sombre/accent,
et **Ferry** (envoi de fichiers entre appareils du réseau local, compatible avec
les apps Windows/macOS).

## Licence

MIT — voir [LICENSE](LICENSE). Contient du code de
[gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) (© Özer Güzel, MIT).

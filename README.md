# DT ModCrew

![DT ModCrew](images/header.jpg)

**Mod manager for Dirt Town: browse and install Nexus mods, and share the same mod set with your friends' crew.**

[Download the latest version](../../releases/latest) · [Nexus Mods page](https://www.nexusmods.com/dirttown/mods/238) · *Français plus bas.*

---

## Features

- **Nexus Mods browser**: every Dirt Town mod on Nexus, with search, categories, sorting, pictures and file lists.
- **Drop-in installs**: download a mod (the free "Slow download" works), drop the file in the *Mods à installer* folder or let DT ModCrew watch your Downloads folder, and it is installed in the right place automatically.
- **Knows where everything goes**: the community Mod Loader, Mod Loader mods, the game's own mods (MODS button), and maps.
- **My mods**: enable, disable or delete mods, see whether each one works with your version of the game.
- **Update alerts**: DT ModCrew checks Nexus every 10 minutes and tells you when one of your mods has a newer version; one click opens the new file.
- **Crew (groups)**: create a group, invite friends with a code, and everyone plays with exactly the same mods. One button switches between *the crew's mods* and *my solo mods*. The leader picks editors who can change the list.
- **Mod settings**: edit the mods' `mod_configs` options as a form.
- **Mod Loader**: install, update, enable or disable veilednet's Dirt Town Mod Loader.
- **Profile backups**, game file verification, logs with errors highlighted.
- **Automatic updates** of DT ModCrew itself.
- Windows 11 look, light and dark mode. Portable: everything stays in its own folder.
- English, French and Russian interface (language menu at the bottom left). More languages can be added by anyone: see [lang](lang/README.md).

## Screenshots

**Crew: play with the same mods as your friends**

![Crew page](images/crew.jpg)

**Every Dirt Town mod on Nexus, installed in one click**

![Nexus Mods page](images/nexus.jpg)

**Mod settings as a form**

![Mod settings page](images/settings.jpg)

## Requirements

- Windows 10 or 11
- Dirt Town (Steam), launched at least once

## Installation

1. Download `DT.ModCrew.exe` from the [Releases](../../releases) page.
2. Put it in a folder of its own (for example `Documents\DT ModCrew`). It creates its folders next to itself.
3. Double-click it. The program is not signed, so Windows may show *"Windows protected your PC"*: click **More info** then **Run anyway**.

No installer, no Python needed. Close Dirt Town before installing or changing mods.

## Playing with friends (crew)

- **Leader**: *Group* page > *Create a group*. A guide walks you through pasting a small Google Apps Script into your own Google account (about 5 minutes, once). The crew's files are kept in a folder of your Google Drive.
- **Friends**: *Group* page > *Join a group*, paste the invitation code. No account needed.

Keep your crew between friends: mod authors do not always allow redistribution.

## Good to know

- After a game update, some mods stop working until their authors update them. DT ModCrew shows for each mod whether it is compatible with your game version.
- DT ModCrew never modifies `dirttown.exe` or `data.pack`.

## Disclaimer

DT ModCrew is a free fan project. It is **not affiliated with or endorsed by Skyturns, Dirt Town or Nexus Mods**. All trademarks belong to their owners.

The software is provided **"as is", without warranty of any kind**. Use it at your own risk and back up your profile (Home > *Back up my profile*) before big changes.

Mods belong to their authors. Sharing mods in a group is meant for private use between friends; each user is responsible for what they share.

## Credits

Built with Python, Tkinter, [Pillow](https://python-pillow.org/), [sv-ttk](https://github.com/rdbende/Sun-Valley-ttk-theme) and PyInstaller. Their licenses are listed in `MENTIONS-TIERS.txt`, published with each release.

Thanks to veilednet for the Dirt Town Mod Loader and to the Dirt Town modding community.

## License

© 2026 TimmiX. All rights reserved.
You may download and use DT ModCrew for free. Copying, modifying or republishing it requires the author's permission.

---
---

# DT ModCrew (français)

**Gestionnaire de mods pour Dirt Town : parcourez et installez les mods Nexus, et partagez les mêmes mods avec votre groupe d'amis.**

[Télécharger la dernière version](../../releases/latest) · [Page Nexus Mods](https://www.nexusmods.com/dirttown/mods/238) · Les captures d'écran sont plus haut (interface en anglais ; le français se choisit en bas à gauche).

## Fonctions

- **Nexus Mods intégré** : tous les mods Dirt Town de Nexus, avec recherche, catégories, tri, images et liste des fichiers.
- **Installation automatique** : téléchargez un mod (le « Slow download » gratuit suffit), déposez le fichier dans le dossier *Mods à installer* ou laissez DT ModCrew surveiller vos Téléchargements : il est installé au bon endroit tout seul.
- **Sait où va chaque chose** : le Mod Loader communautaire, les mods du Loader, les mods du jeu (bouton MODS) et les cartes.
- **Mes mods** : activer, désactiver, supprimer, et voir si chaque mod marche avec votre version du jeu.
- **Mises à jour des mods** : DT ModCrew relit Nexus toutes les 10 minutes et signale quand un de vos mods a une version plus récente ; un clic ouvre le nouveau fichier.
- **Groupe** : créez un groupe, invitez vos amis avec un code, et tout le monde joue avec exactement les mêmes mods. Un bouton passe des *mods du groupe* à *mes mods solo*. Le chef choisit les éditeurs qui peuvent changer la liste.
- **Réglages des mods** : les options `mod_configs` des mods, sous forme de formulaire.
- **Mod Loader** : installer, mettre à jour, activer ou désactiver le Dirt Town Mod Loader de veilednet.
- **Sauvegardes du profil**, vérification des fichiers du jeu, journaux avec les erreurs en couleur.
- **Mise à jour automatique** de DT ModCrew lui-même.
- Interface en français, anglais et russe (menu de langue en bas à gauche). Chacun peut proposer une langue : voir [lang](lang/README.md).
- Style Windows 11, mode clair et sombre. Portable : tout reste dans son dossier.

## Configuration requise

- Windows 10 ou 11
- Dirt Town (Steam), lancé au moins une fois

## Installation

1. Téléchargez `DT.ModCrew.exe` sur la page [Releases](../../releases).
2. Mettez-le dans un dossier à lui (par exemple `Documents\DT ModCrew`) : il crée ses dossiers à côté de lui.
3. Double-cliquez dessus. Le programme n'est pas signé : si Windows affiche *« Windows a protégé votre ordinateur »*, cliquez **Informations complémentaires** puis **Exécuter quand même**.

Pas d'installation, pas besoin de Python. Fermez Dirt Town avant d'installer ou de changer des mods.

## Jouer entre amis (groupe)

- **Le chef** : page *Groupe* > *Créer un groupe*. Un guide vous fait coller un petit script Google (Apps Script) dans votre propre compte Google (environ 5 minutes, une seule fois). Les fichiers du groupe sont gardés dans un dossier de votre Google Drive.
- **Les amis** : page *Groupe* > *Rejoindre un groupe*, collez le code d'invitation. Aucun compte nécessaire.

Gardez votre groupe entre amis : les auteurs des mods n'autorisent pas toujours leur redistribution.

## À savoir

- Après une mise à jour du jeu, certains mods ne marchent plus tant que leurs auteurs ne les ont pas mis à jour. DT ModCrew indique pour chaque mod s'il est compatible avec votre version du jeu.
- DT ModCrew ne modifie jamais `dirttown.exe` ni `data.pack`.

## Avertissement

DT ModCrew est un projet de fan, gratuit. Il **n'est ni affilié ni approuvé par Skyturns, Dirt Town ou Nexus Mods**. Les marques appartiennent à leurs propriétaires.

Le logiciel est fourni **« tel quel », sans aucune garantie**. Utilisez-le à vos risques et sauvegardez votre profil (Accueil > *Sauvegarder mon profil*) avant les gros changements.

Les mods appartiennent à leurs auteurs. Le partage en groupe est destiné à un usage privé entre amis ; chacun reste responsable de ce qu'il partage.

## Crédits

Réalisé avec Python, Tkinter, [Pillow](https://python-pillow.org/), [sv-ttk](https://github.com/rdbende/Sun-Valley-ttk-theme) et PyInstaller. Leurs licences sont dans `MENTIONS-TIERS.txt`, publié avec chaque version.

Merci à veilednet pour le Dirt Town Mod Loader et à la communauté de modding de Dirt Town.

## Licence

© 2026 TimmiX. Tous droits réservés.
Vous pouvez télécharger et utiliser DT ModCrew gratuitement. Le copier, le modifier ou le republier demande l'accord de l'auteur.

# Les applis PoulApp

Une famille de petites applis en français, pour un cercle privé. Elles marchent
seules et sans compte ; un compte commun, facultatif, les relie et retrouve
tout sur un autre appareil, chiffré avant de partir. PoulPécule est la seule à
le demander.

Ce dépôt ne contient pas de code : seulement la liste des versions que les
applis lisent, et les fichiers des applis qui n'ont pas de dépôt public.

## Télécharger

<!-- versions -->
| Appli | Version | Android | PC Linux |
| --- | --- | --- | --- |
| **PoulPlan** · Mon agenda | 1.10.0 | [APK](https://github.com/LouisLePoulpe/Poulplan/releases/download/v1.10.0/PoulPlan-1.10.0.apk) (29 Mo) | [archive](https://github.com/LouisLePoulpe/Poulplan/releases/download/v1.10.0/PoulPlan-1.10.0-linux-x86_64.tar.gz) (15 Mo) |
| **PoulPoints** · Mes tâches | 0.14.0 | [APK](https://github.com/LouisLePoulpe/Poulpoints/releases/download/v0.14.0/PoulPoints-0.14.0.apk) (22 Mo) | [archive](https://github.com/LouisLePoulpe/Poulpoints/releases/download/v0.14.0/PoulPoints-0.14.0-linux-x86_64.tar.gz) (12 Mo) |
| **PoulPitance** · Repas et courses | 1.3.0 | [APK](https://github.com/LouisLePoulpe/PoulApp/releases/download/PoulPitance-1.3.0/PoulPitance-1.3.0.apk) (26 Mo) | [archive](https://github.com/LouisLePoulpe/PoulApp/releases/download/PoulPitance-1.3.0/PoulPitance-1.3.0-linux-x86_64.tar.gz) (14 Mo) |
| **PoulPécule** · Mes comptes | 2.4.5 | [APK](https://github.com/LouisLePoulpe/mes-comptes/releases/download/v2.4.5/Poulpecule-2.4.5.apk) (5 Mo) | [archive](https://github.com/LouisLePoulpe/mes-comptes/releases/download/v2.4.5/PoulPecule-2.4.5-linux-x86_64.tar.gz) (2 Mo) |
| **PoulPicto** · Mes notes | 0.3.2 | [APK](https://github.com/LouisLePoulpe/PoulApp/releases/download/PoulPicto-0.3.2/PoulPicto-0.3.2.apk) (34 Mo) | [archive](https://github.com/LouisLePoulpe/PoulApp/releases/download/PoulPicto-0.3.2/PoulPicto-0.3.2-linux-x86_64.tar.gz) (18 Mo) |
| **PoulPause** · Mes limites | 4.1.2 | [APK](https://github.com/LouisLePoulpe/PoulApp/releases/download/PoulPause-4.1.2/PoulPause-4.1.2.apk) (0,4 Mo) | — |
<!-- /versions -->

**Une seule suffit pour commencer** : dans l'appli, touche le poulpe en haut à
gauche. « La famille Poulp » installe et met à jour les autres (PoulPause passe
la main à l'une d'elles, car elle n'a pas accès à Internet).

### Sur Android

Ouvre le fichier `.apk`. La première fois, Android demande d'autoriser
l'installation depuis ton navigateur, puis depuis l'appli qui installe les
autres.

### Sur PC Linux (KDE Plasma 6, x86-64)

Décompresse l'archive, puis lance `./installer.sh` dans son dossier. Tout se
range dans ton dossier personnel, sans droits d'administrateur, et tes données
sont copiées dans `~/PoulApp-sauvegardes` avant chaque changement. PoulPécule a
besoin de WebKitGTK 4.1.

## Ce que font les applis avec cette liste

- « La famille Poulp » la lit quand on l'ouvre.
- Avec un compte PoulApp, elle est aussi lue à l'ouverture de l'appli, au plus
  toutes les six heures, pour proposer les nouvelles versions. « Plus tard »
  les met de côté une semaine.
- Rien ne s'installe sans accord. Un fichier n'est accepté que s'il vient de ce
  compte GitHub et que son empreinte est la bonne ; sur Android, sa signature
  est contrôlée aussi.
- GitHub voit l'adresse IP de l'appareil, comme pour toute page web, et rien
  d'autre.

# Installation des applications

## Installation de l'éditeur de code JetBrains Rider

Ouvrez votre [Jetbrains toolbox](https://www.jetbrains.com/toolbox-app/) et installez Rider

![Capture d'écran 2023-10-09 133137](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681686/cdca23f7-2871-4280-9872-f31f520850fb)

il y'a d'autres solutions comme [visual studio code](https://code.visualstudio.com) mais pour lui on vous laisse faire

## Installation de Unity

Télécharger Unity sur [https://unity.com/fr/download](https://unity.com/fr/download) et installez le

Pour obtenir une licence Student pour Unity il faut passer par ce formulaire : [https://unity.com/fr/products/unity-student](https://unity.com/fr/products/unity-student)

### Moteur de jeu

Une fois Unity Hub installé il faut passer à l'installation du moteur de jeu, grâce au bouton bleu _Install editor_ dans l'onglet _Installs_.
Pour ce projet, il faut choisir la version 2021.3.22f1 en ajoutant le module Android Build Support et désactiver Microsoft Visual Studio Community 2019.

Il se peut que cette version est été archivé aller sur téléchargé la sur [https://unity.com/releases/editor/archive](https://unity.com/releases/editor/archive)  et chercher la bonne version. Utilisez le bouton _Unity hub pour l'installer_

![image](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681686/56600aab-ca6d-42e3-9c7a-361e2273fe3e)

Avant de cliquer _continue_ assurez vous d'avoir ces cases de cochées (Pour l'exemple nous avons du utiliser une version ultérieur unique pour vous montrer ce screen)

![image](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681686/7ba7eb90-dc8a-41c9-a3de-f6ecc6273b8a)

## Installation de github desktop

installer [github desktop](https://desktop.github.com) est optionnel mais est fortement recommandé !

l'installtion de ce programme facilite grandement le transfert des fichiers modifiés directement par Unity, qui ne sont par forcément capté par les intégrations github des éditeurs de code 

![Capture d'écran 2023-10-09 140449](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681686/1b49ea6f-5039-4c74-b896-65202aae8b35)

# Récupérer le projet et synchroniser les différentes applications

## récupération sur github

Nous allons utiliser [github desktop](https://desktop.github.com) pour récupérer le projet 

Allez sur [la page principal du projet](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic) et cliquer sur le bouton _Code_

![image](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681686/49596979-ccb4-46bf-bbff-195b964c2baf)

Cliquez le bouton _Open with github desktop_ et récupérer le projet

## Rajouter le projet sur Unity

Ouvrez Unity hub et cliquez sur la flèche sur le bouton _Open_ et appuyez sur _Add project from disk_ et retrouvez là où vous avez précédemment rajouté le projet 

Un exemple du chemin d'accès : _C:\Users\UTILISATEUR\Documents\GitHub\2023-JES-PO-Diagnostic_

![image](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681686/11a20079-e76d-4dd2-a8c4-e20d71062fcb)

## Lier Rider et Unity

Ouvrez Unity et un projet et allez dans _Edit -> preferences -> externals tools_

![image](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681686/3ab756b7-160a-421a-8d56-9121ebc30867)

Utilisez le bouton _regenerate project files_ (un redémarrage peut aider)

Maintenant quand vous ouvrirez vos scripts Rider sera l'éditeur de code par défaut
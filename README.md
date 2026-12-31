# Keyslide — Macropad Arduino

**Un contrôleur USB personnalisable pour simplifier les actions du quotidien sur PC.**

Keyslide est un projet personnel qui combine électronique, programmation embarquée et automatisation sur ordinateur. L'objectif est de regrouper des raccourcis clavier et des commandes de volume sur un périphérique physique, afin de gagner du temps sans quitter l'application en cours.

## Aperçu

<!-- PHOTO 1 : remplace la ligne suivante par ![Vue générale du macropad](photos/vue-generale.jpg) -->
> **📷 Photo à ajouter : vue générale du macropad assemblé**

## Fonctionnalités

- **12 touches programmables** : déclenchement de raccourcis clavier ou d'actions personnalisées (F13 à F24).
- **3 potentiomètres** : réglage du volume et contrôle de paramètres sur le PC.
- **Connexion USB** : transmission des raccourcis et des valeurs des potentiomètres.
- **Macros personnalisables** : association des touches à des actions via AutoHotkey, comme ouvrir une application ou couper le son.

## Fonctionnement

Le microcontrôleur lit les 12 touches et les valeurs analogiques des potentiomètres. Deux types de communication sont utilisés pour dialoguer avec l'ordinateur :

| Entrée physique | Traitement | Action sur le PC |
| :--- | :--- | :--- |
| Touches | Arduino Pro Micro · USB HID | Raccourcis et macros AutoHotkey |
| Potentiomètres | Arduino Pro Micro · Liaison série | Lecture des valeurs par un script Python et réglage du volume |

<!-- PHOTO 2 : remplace la ligne suivante par ![Électronique et câblage](photos/electronique.jpg) -->
> **📷 Photo à ajouter : électronique et câblage du prototype**

## Technologies utilisées

| Technologie | Rôle dans le projet |
| :--- | :--- |
| **Arduino Pro Micro** | Microcontrôleur et interface avec les touches et les potentiomètres |
| **C++ / Arduino** | Programmation du firmware, lecture des entrées |
| **USB HID** | Émulation d'un clavier USB |
| **Communication série** | Transmission des valeurs des potentiomètres au PC |
| **AutoHotkey** | Déclenchement et personnalisation des raccourcis Windows |
| **Python** | Lecture et traitement des données série côté ordinateur |
| **Modélisation 3D** | Conception mécanique du macropad |

## Conception et réalisation

Le projet couvre la chaîne complète, depuis les commandes physiques jusqu'aux actions exécutées sur l'ordinateur : programmation du microcontrôleur, communication USB, développement de scripts côté PC et conception mécanique.

<!-- PHOTO 3 : remplace la ligne suivante par ![Macropad en situation d'utilisation](photos/utilisation.jpg) -->
> **📷 Photo à ajouter : macropad en situation d'utilisation ou rendu 3D**

## Organisation du dépôt

| Dossier | Contenu |
| :--- | :--- |
| [`3d/`](3d/) | Fichiers de modélisation 3D |
| [`programme/`](programme/) | Fichiers du programme |
| [`icons/`](icons/) | Icônes du projet |

## État du projet

Les commandes de base sont opérationnelles. Des améliorations restent possibles, notamment des configurations de touches supplémentaires et une personnalisation plus poussée des macros.

---

Projet personnel réalisé par **Luka Pieres**.

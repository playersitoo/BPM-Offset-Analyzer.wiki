# BPM & Offset Analyzer — Manuel d'Utilisation

Bienvenue dans la documentation officielle de **BPM & Offset Analyzer**, un outil d'analyse audio modulaire conçu spécifiquement pour optimiser le flux de travail des mappers d'osu!.

---

## Table des Matières

1. **[Introduction et Fonctionnalités](#introduction-et-fonctionnalités)**
2. **[Guide d'Installation et Première Utilisation](#guide-dinstallation-et-première-utilisation)**
3. **[Comment Fonctionne l'Analyse](#comment-fonctionne-lanalyse)**
4. **[Manuel Étape par Étape](#manuel-étape-par-étape)**
5. **[Foire Aux Questions et Support](#foire-aux-questions-et-support)**

---

## 1. Introduction et Fonctionnalités
Cette application automatise la détection des changements de BPM et des offsets directement à partir de fichiers audio, permettant aux créateurs de gagner du temps lors de la synchronisation rythmique.

* **Interface Intuitive :** Conçue sous un thème sombre minimaliste.
* **Traitement Local :** Toute l'analyse est effectuée localement sur votre PC à l'aide de scripts Python optimisés.
* **Compatibilité :** Conçue pour s'intégrer parfaitement aux exigences de mapping d'osu!.

---

## 2. Guide d'Installation et Première Utilisation
1. Rendez-vous dans la section **Releases** du dépôt et téléchargez l'archive `.zip` correspondant à la version Alpha.
2. Décompressez l'archive à l'emplacement de votre choix.
3. Ouvrez le dossier résultant et recherchez le fichier exécutable (`main.exe`) dans le dossier `main/`.
4. Consultez le fichier `README.txt` inclus à la racine du paquet si vous avez besoin de références rapides dans différentes langues.

---

## 3. Comment Fonctionne l'Analyse
Le moteur de l'application examine les transitoires audio et la densité spectrale pour estimer les temps principaux et les variations de tempo, générant une liste détaillée des offsets et des battements par minute (BPM).

---

## 4. Manuel Étape par Étape
1. **Lancez l'application** en exécutant le fichier principal.
2. **Chargez le fichier audio** de la chanson que vous souhaitez analyser.
3. **Exécutez l'analyse** et attendez que le système traite les métriques.
4. **Examinez la liste des résultats** générée à l'écran avec les changements de BPM et leurs horodatages exacts.

---

## 5. Foire Aux Questions et Support
* **Que dois-je faire si l'analyse diffère légèrement du rythme ?** *(Section d'ajustement manuel bientôt disponible)*.
* **Où signaler des bugs ?** Vous pouvez ouvrir un *Issue* directement dans le dépôt GitHub du projet.
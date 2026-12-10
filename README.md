<p align="center">
  <img src="docs/icon.png" width="120" alt="Icône DartBrew">
</p>

<h1 align="center">DartBrew</h1>

<p align="center"><b>La borne de fléchettes dans ta poche.</b><br>
Compte les points comme sur une vraie borne de bar : X01, Cricket, Cut Throat, jeux de soirée, équipes et tournois.</p>

<p align="center">
  <a href="https://github.com/cyb3rkas3r/DartBrew/releases/latest/download/DartBrew.apk"><img src="https://img.shields.io/badge/Android-Télécharger%20l'APK-1f8a4c?style=for-the-badge&logo=android&logoColor=white" alt="Télécharger l'APK Android"></a>
  <a href="https://dartbrew.vercel.app"><img src="https://img.shields.io/badge/iPhone-dartbrew.vercel.app-c8202f?style=for-the-badge&logo=apple&logoColor=white" alt="Version iPhone sur dartbrew.vercel.app"></a>
</p>

<p align="center">
  <img src="docs/screens/accueil.png" width="260" alt="Écran d'accueil">
  &nbsp;
  <img src="docs/screens/partie-301.png" width="260" alt="Partie de 301">
  &nbsp;
  <img src="docs/screens/cricket-equipes.png" width="260" alt="Cricket en équipes">
</p>

---

## Le principe

Tu joues sur une vraie cible (classique ou électronique sans comptage), et DartBrew fait le travail de la borne : tu touches la zone où ta fléchette s'est plantée sur la cible affichée à l'écran, l'app calcule le score, passe au joueur suivant après 3 fléchettes et garde l'historique de chacun.

Tout se joue sur un seul téléphone, en local, sans compte ni connexion.

## Les jeux

| Jeu | Variantes |
|---|---|
| **X01** | 301, 501, 701, double out en option, finish suggéré (ex. T20 T17 D-Bull) |
| **Cricket** | Standard, Cut Throat, No Score |
| **Count-Up** | le plus gros total gagne |
| **Tour de l'horloge** | du 1 au 20 dans l'ordre |
| **Shanghai** | simple + double + triple du numéro dans la même volée = victoire immédiate |
| **Killer** | chacun son numéro, des vies à faire tomber |
| **Halve-It** | rate la cible du tour et ton score est divisé par deux |

Pour tous les jeux : limite de **10 ou 20 tours**, bull à 25/50 (ou 50 partout), et les règles de chaque jeu sont expliquées directement dans l'app.

## Ce qu'il y a d'autre

- **Équipes** : de 2 à 4 équipes (A à D), score partagé, ordre de passage réglable en glissant les joueurs.
- **Mode tournoi** : équipes en noms libres, poules, calendrier des rencontres, classement, puis phase finale (quarts, demies, finale).
- **Profils joueurs** : historique des parties, moyenne par tour, MPR, records et **heatmap** des zones touchées.
- **Beaux tours animés** : Ton 80, High Ton, Low Ton, Hat Trick, Three in a Bed, Cheval blanc…
- **Podium de fin de partie** avec selfie et carte à partager en Story.
- Cible plein écran avec loupe sous le doigt pour viser juste, bouton « Raté » et annulation de la dernière fléchette.

<p align="center">
  <img src="docs/screens/podium.png" width="200" alt="Podium">
  &nbsp;
  <img src="docs/screens/heatmap.png" width="200" alt="Profil et heatmap">
  &nbsp;
  <img src="docs/screens/tournoi.png" width="200" alt="Phase finale d'un tournoi">
  &nbsp;
  <img src="docs/screens/finish.png" width="200" alt="Finish suggéré">
</p>

## Installation

### Android

1. Télécharge **[DartBrew.apk](https://github.com/cyb3rkas3r/DartBrew/releases/latest/download/DartBrew.apk)** depuis la [dernière release](https://github.com/cyb3rkas3r/DartBrew/releases/latest).
2. Ouvre le fichier sur ton téléphone. Si Android le demande, autorise l'installation d'applications depuis ton navigateur ou ton gestionnaire de fichiers.
3. Lance DartBrew, crée tes joueurs et c'est parti.

Pour mettre à jour, installe simplement le nouvel APK par-dessus l'ancien : tes joueurs et ton historique sont conservés.

### iPhone / iPad

Sur iOS, DartBrew s'utilise directement depuis le navigateur, à l'adresse **[dartbrew.vercel.app](https://dartbrew.vercel.app)**. Pour l'avoir comme une vraie app :

1. Ouvre **https://dartbrew.vercel.app** dans **Safari**.
2. Appuie sur le bouton **Partager** (le carré avec la flèche vers le haut).
3. Choisis **« Sur l'écran d'accueil »**, puis **Ajouter**.

L'icône DartBrew apparaît sur ton écran d'accueil et l'app s'ouvre en plein écran, comme une application installée.

> La version web fonctionne aussi sur ordinateur ou sur n'importe quel téléphone : ouvre simplement le lien.

## Technique

- Application **Flutter** (Android, iOS via le web, PWA).
- Moteur de jeu testé séparément de l'interface.
- Données stockées uniquement sur le téléphone.

## Feuille de route

- Publication sur le Google Play Store
- Mode entraînement solo (Bob's 27, finishs)
- Sets et legs

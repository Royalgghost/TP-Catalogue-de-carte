# TP - Catalogue de cartes

Application mobile développée avec React Native et Expo pour afficher une liste de cartes informatives. Chaque carte contient :

- un titre
- une description
- une image
- un bouton permettant d’ouvrir le site officiel associé

Ce projet sert de support pédagogique pour découvrir les composants React Native, la liste dynamique, les images et les liens externes.

## 🚀 Fonctionnalités

- Affichage d’une liste de cartes
- Données chargées depuis un fichier JSON
- Rendu visuel simple et moderne
- Bouton “Visiter le site officiel” pour ouvrir un lien externe
- Compatible avec Expo pour exécution sur mobile et web

## 🧰 Stack technique

- React Native
- Expo
- JavaScript
- JSON pour les données

## 📁 Structure du projet

```bash
TP-Catalogue-de-carte/
├── App.js
├── app.json
├── index.js
├── package.json
├── package-lock.json
├── assets/
├── components/
│   ├── CardItem.js
│   └── CardList.js
├── data/
│   └── cards.json
├── .gitignore
└── README.md
```

## 🏗️ Description des fichiers

- `App.js` : point d’entrée de l’application
- `components/CardList.js` : affiche la liste des cartes
- `components/CardItem.js` : affiche une carte individuelle avec son contenu
- `data/cards.json` : contient les données des cartes
- `app.json` : configuration Expo

## ⚙️ Prérequis

Avant de lancer le projet, assure-toi d’avoir installé :

- Node.js
- npm
- Expo CLI (ou utiliser `npx expo`)

## 📦 Installation

```bash
git clone https://github.com/Royalgghost/TP-Catalogue-de-carte.git
cd TP-Catalogue-de-carte
npm install
```

## ▶️ Lancer le projet

```bash
npx expo start
```

Ensuite :

- appuyer sur `a` pour lancer sur Android
- appuyer sur `i` pour lancer sur iOS
- appuyer sur `w` pour lancer dans le navigateur web

## 📌 Données du projet

Les cartes sont définies dans le fichier :

```bash
data/cards.json
```

Exemple :

```json
[
  {
    "id": "1",
    "title": "React Native",
    "description": "Apprends à créer des apps mobiles cross-platform.",
    "image": "https://reactnative.dev/img/tiny_logo.png",
    "url": "https://reactnative.dev"
  }
]
```

## 📝 Remarques

Ce projet est une petite application d’apprentissage qui montre comment :

- structurer une app React Native
- afficher des listes dynamiques
- utiliser des composants réutilisables
- gérer des éléments visuels et des liens externes

## 📜 Licence

Aucune licence n’est explicitement indiquée dans le dépôt pour le moment.

---

Projet réalisé dans le cadre d’un travail universitaire / pédagogique.

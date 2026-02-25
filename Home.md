# 🎴 TCG Arena - Management System

[![Stack](https://img.shields.io/badge/Stack-Fullstack%20TypeScript-blue)](https://www.typescriptlang.org/)
[![Framework](https://img.shields.io/badge/Frontend-React-61DAFB?logo=react)](https://reactjs.org/)
[![Backend](https://img.shields.io/badge/Backend-Node.js-339933?logo=node.js)](https://nodejs.org/)
[![Database](https://img.shields.io/badge/Database-PostgreSQL-336791?logo=postgresql)](https://www.postgresql.org/)

> **TCG Arena** est une plateforme web permettant de collectionner, gérer et constituer des decks pour un jeu de cartes à collectionner. Ce projet implémente les mécaniques fondamentales d'un TCG : économie, probabilités de boosters et règles de deck-building.

---

## 📖 Sommaire
1. [🚀 Aperçu du Projet](#-aperçu-du-projet)
2. [🛠 Stack Technique](#-stack-technique)
3. [📊 Modélisation & Conception](#-modélisation--conception)
4. [🏃 Méthode Agile](#-méthode-agile)
5. [⚙️ Installation](#️-installation)

---

## 🚀 Aperçu du Projet

### Fonctionnalités Clés (MVP)
* **Système de Collection** : Visualisation dynamique des cartes avec filtres avancés.
* **Générateur de Boosters** : Algorithme de tirage aléatoire (60% Communes, 25% Rares, 12% Épiques, 3% Légendaires).
* **Éditeur de Deck** : Validation stricte (20 cartes, limite de 3 exemplaires identiques).
* **Économie Joueur** : Système de crédits et progression par niveau.

---

## 🛠 Stack Technique

| Secteur | Technologie | Rôle |
| :--- | :--- | :--- |
| **Frontend** | `React` + `TypeScript` | Interface utilisateur & Gestion d'état |
| **Backend** | `Node.js` + `Express` | API REST & Logique métier |
| **Base de données** | `PostgreSQL` | Persistance des données relationnelles |
| **Documentation** | `Swagger / OpenAPI` | Spécification des endpoints API |
| **Tests** | `Jest` | Validation des règles métier unitaires |

---

## 📊 Modélisation & Conception

L'ensemble des diagrammes techniques est disponible dans le dossier `/docs`.

---

## 🏃 Méthode Agile

Nous utilisons Scrum pour piloter le développement avec des itérations hebdomadaires.

Sprint 1 : Authentification JWT & Schéma DB.

Sprint 2 : Système de Collection & Filtres.

Sprint 3 : Logique de Boosters & Deck Builder.

Sprint 4 : UI/UX & Tests finaux.

👉 [Consulter les User Stories](https://www.google.com/search?q=./docs/USER_STORIES.md)

---

## ⚙️ Installation

`# Cloner le projet`
`git clone [https://github.com/votre-repo/tcg-arena.git](https://github.com/votre-repo/tcg-arena.git)`

`# Installer les dépendances`
`npm install`

`# Lancer le projet en mode dev`
`npm run dev`


Projet réalisé dans le cadre de la formation Développeur Fullstack - 2026
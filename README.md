# 📱 TP1 – Première Application Android avec Base Locale (SQLite)

> **ISETCom – STIC L2 – Développement d'Applications Mobiles**
> Travaux Pratiques n°1 — Encadré par **S. Zoghlami**

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=flat&logo=sqlite&logoColor=white)

## 🎯 Objectif

Ce TP a pour but d'initier les étudiants au développement Android natif en créant une application simple qui permet de :

- ✏️ **Saisir** un nom via un champ de texte
- 💾 **Enregistrer** ce nom dans une base de données locale (SQLite)
- 📋 **Afficher** la liste de tous les noms enregistrés dans une `RecyclerView`

Ce projet pédagogique couvre les briques de base indispensables à tout développeur Android débutant : interface XML, persistance locale avec SQLite, et affichage dynamique de listes.

---

## 🧱 Architecture du projet

```
TP1-Android-SQLite/
│
├── app/src/main/
│   ├── java/.../
│   │   ├── MainActivity.kt        # Écran principal et logique de l'application
│   │   ├── DatabaseHelper.kt      # Gestion de la base SQLite (CRUD)
│   │   └── NameAdapter.kt         # Adapter pour la RecyclerView
│   │
│   └── res/layout/
│       └── activity_main.xml      # Interface graphique (EditText, Button, RecyclerView)
│
└── README.md
```

---

## 🧩 Détail des composants

### 1️⃣ Interface graphique — `activity_main.xml`

L'écran est construit avec un `LinearLayout` vertical contenant trois éléments :

| Élément | Rôle |
|---|---|
| `EditText` | Zone de saisie du nom |
| `Button` | Déclenche l'enregistrement |
| `RecyclerView` | Affiche la liste des noms enregistrés |

### 2️⃣ Base de données — `DatabaseHelper.kt`

Classe héritant de `SQLiteOpenHelper`, responsable de :
- la création de la table `students (id, name)`,
- l'insertion d'un nouveau nom (`insertName`),
- la récupération de tous les noms enregistrés (`getAllNames`).

### 3️⃣ Adapter de liste — `NameAdapter.kt`

Adapter `RecyclerView.Adapter` chargé d'afficher dynamiquement chaque nom :
- `onCreateViewHolder()` : crée une ligne de la liste,
- `onBindViewHolder()` : injecte la donnée dans la ligne,
- `update()` : rafraîchit la liste après un ajout.

### 4️⃣ Activité principale — `MainActivity.kt`

Relie l'interface et la base de données :
- initialise la `RecyclerView` avec les données existantes,
- écoute le clic sur le bouton **Enregistrer**,
- insère le nom saisi puis rafraîchit la liste affichée.

---

## ⚙️ Technologies utilisées

- **Langage :** Kotlin
- **Plateforme :** Android (vues classiques, sans Jetpack Compose)
- **Persistance :** SQLite (via `SQLiteOpenHelper`, sans Room)
- **Affichage de liste :** `RecyclerView` + `RecyclerView.Adapter`

---

## 🚀 Installation et exécution

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/<votre-utilisateur>/<nom-du-repo>.git
   ```
2. Ouvrir le projet avec **Android Studio**.
3. Laisser Gradle synchroniser les dépendances.
4. Lancer l'application sur un émulateur ou un appareil physique (API 21+).

---

## 📚 Notions pédagogiques abordées

- Structuration d'une interface en **XML**
- Cycle de vie d'une `Activity`
- Création et gestion d'une base **SQLite** sans ORM
- Pattern **Adapter/ViewHolder** pour les listes dynamiques
- Liaison entre la UI et la couche de données (écouteurs d'événements)

---

## 👤 Auteur

**S. Zoghlami**
Enseignant-chercheur — Département Génie Industriel
*ISETCom — Développement d'Applications Mobiles, STIC L2*

---

## 📄 Licence

Projet pédagogique à but éducatif — libre d'utilisation dans un cadre académique.

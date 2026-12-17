# Cinematheque
# 🎬 Ma Cinéthèque

Une cinéthèque personnelle au style cartoon pour suivre tout ce que tu as vu, ce que tu regardes et ce que tu veux voir : **films, séries, animés, manga et manhwa**.

Tout tient dans un seul fichier : `cinetheque.html` (HTML + CSS + JavaScript, sans installation ni serveur).

---

## 🚀 Démarrage

1. Ouvre `cinetheque.html` dans ton navigateur (Chrome, Firefox, Edge, Safari…).
2. Va dans **⚙️ Réglages** et colle ta clé API TMDb v3 (voir plus bas).
3. Va dans **🔍 Recherche** pour ajouter tes premiers titres.

Une connexion Internet est nécessaire pour la recherche et l'affichage des affiches.

---

## ✨ Fonctionnalités

### 📚 Ma collection
- Grille de cartes avec affiche, titre, année et type.
- **Statut en un clic** grâce aux points de couleur :
  - 🟢 **Vu**
  - 🟠 **En cours**
  - 🔴 **À voir**
- **Note sur 5 étoiles** en cliquant directement sur les étoiles (recliquer sur la même étoile remet la note à 0).
- Filtres par type (film, série, animé, manga, manhwa) et par statut.
- Recherche dans ta collection, tri (plus récents, titre A→Z, meilleures notes, année).
- Statistiques en haut : nombre de titres, répartition par statut, note moyenne.
- Au survol d'une carte : ✏️ modifier, 🗑️ supprimer (toujours visibles sur mobile).

### 🔍 Recherche
- Recherche de titres par type ou tous types à la fois.
- **Films et séries** : via TMDb (nécessite ta clé API).
- **Animés, manga, manhwa** : via AniList (aucune clé nécessaire).
  - Manga = œuvres d'origine japonaise, manhwa = œuvres d'origine coréenne.
- Ajout direct avec le statut de ton choix (vert, orange ou rouge).
- Les titres déjà présents sont signalés.

### ➕ Ajout manuel
- Bouton **＋** en bas à droite pour ajouter un titre à la main.
- Tu peux fournir **un lien d'affiche (URL)** quand TMDb n'en a pas.
- Le lien d'affiche reste modifiable via ✏️ sur la carte.

### 🎨 Thèmes
15 thèmes sombres : Nuit, Forêt, Océan, Bonbon, Lave, Minuit, Néon, Café, Crépuscule, Menthe, Sakura, Toxique, Glace, Rubis.
Le thème choisi est mémorisé et inclus dans l'export.

### 💾 Export / Import
- **Exporter** : télécharge un fichier `cinetheque-AAAA-MM-JJ.json`.
- **Importer** : charge ce fichier sur un autre appareil, avec le choix de **remplacer** ou **fusionner** avec la collection existante.
- Case à cocher pour inclure (ou non) ta clé API dans l'export.

---

## 🔑 Obtenir une clé API TMDb

1. Crée un compte sur [themoviedb.org](https://www.themoviedb.org).
2. Va dans **Paramètres → API** et fais une demande de clé (usage personnel).
3. Copie la **clé API (v3 auth)** et colle-la dans **Réglages → Clé API TMDb**.

Sans clé, la recherche de films et séries est désactivée, mais tu peux toujours les ajouter à la main avec un lien d'affiche, et les animés/mangas fonctionnent normalement.

---

## 🔒 Données et confidentialité

- Toutes tes données (collection, thème, clé API) sont stockées **dans le navigateur de l'appareil** (`localStorage`). Il n'y a pas de serveur ni de compte.
- Les seules requêtes externes sont envoyées à TMDb, AniList, aux serveurs d'affiches et à Google Fonts.
- Vider les données du navigateur efface la collection : **pense à exporter régulièrement** pour garder une sauvegarde.
- Les données ne se synchronisent pas automatiquement entre appareils : utilise l'export puis l'import.

---

## 🛠️ Notes techniques

- Aucune dépendance, aucun build : un fichier statique.
- Polices : *Bangers* et *Fredoka* (Google Fonts, avec repli sur les polices système hors ligne).
- Format d'export : JSON (`{ app, version, exported, items[], settings }`).
- Chaque titre contient : `id`, `title`, `type`, `year`, `poster`, `status` (`vu`, `encours`, `avoir`), `rating` (0 à 5), `src`, `srcId`, `added`.

---

## ❓ Problèmes fréquents

| Problème | Solution |
|---|---|
| Aucun film/série dans la recherche | Vérifie que la clé API TMDb v3 est enregistrée dans Réglages. |
| Message « Erreur de connexion » | Vérifie ta connexion et ta clé ; AniList ou TMDb peuvent être temporairement indisponibles. |
| Une affiche ne s'affiche pas | Modifie le titre (✏️) et colle un lien direct vers une image (`.jpg`, `.png`…). |
| Collection vide sur un autre appareil | C'est normal : exporte depuis le premier appareil, puis importe le fichier. |

---

## 📜 Crédits

- Données films et séries : [TMDb](https://www.themoviedb.org). Ce produit utilise l'API TMDb mais n'est ni approuvé ni certifié par TMDb.
- Données animés, manga, manhwa : [AniList](https://anilist.co).

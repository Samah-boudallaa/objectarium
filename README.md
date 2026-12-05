<div align="center">

# Objectarium

**Un laboratoire interactif pour maîtriser la conception orientée objet.**
Concepts, mémorisation, entraînement, études de cas et défis chronométrés, dans un seul fichier HTML.

[![Démo](https://img.shields.io/badge/Démo_en_ligne-8b5cf6?style=for-the-badge)](https://samah-boudallaa.github.io/objectarium/)

![HTML5](https://img.shields.io/badge/HTML5-e34f26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572b6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)
![Dépendances](https://img.shields.io/badge/dépendances-0-34d399)
![Offline](https://img.shields.io/badge/offline-ready-22d3ee)
![Licence](https://img.shields.io/badge/licence-MIT-8b5cf6)

[Aperçu](#aperçu) · [Fonctionnalités](#fonctionnalités) · [Démarrage](#démarrage-rapide) · [Raccourcis](#raccourcis-clavier) · [Architecture](#architecture) · [Personnalisation](#personnalisation) · [Roadmap](#roadmap)

</div>

---

## Aperçu

Objectarium transforme les notions fondamentales de la programmation orientée objet en un **parcours actif** : on lit, on mémorise, on s'entraîne, on code, puis on se met en situation réelle.

Pas de compte, pas de serveur, pas de build : on ouvre le fichier, on travaille. La progression est enregistrée localement dans le navigateur.

| | |
|---|---|
| **12 fiches** de synthèse | **34 flashcards** recto/verso |
| **70 questions** à choix multiples | **3 études de cas** avec implémentation |
| **Défi chronométré** de 60 à 120 min | **3 langages** : Java, C++, Python |

---

## Fonctionnalités

### Tableau de bord
- Progression globale et par section
- Mise en avant de la prochaine étape recommandée
- Liste des points à retravailler et historique des défis

### Fiches de synthèse
- 12 sections couvrant paradigmes, classes et objets, les quatre piliers, responsabilités (CRC, cohésion, couplage), mémoire, valeur et référence, invariants et contrats, constructeurs, membres de classe, égalité et hachage
- Aide-mémoire de **syntaxe comparée** Java / C++ / Python
- Sommaire latéral avec suivi de maîtrise (« Maîtrisé, section suivante »)
- Tout ouvrir / tout fermer, recherche intégrée

### Flashcards
- Cartes retournables en 3D
- Tri « Je sais » / « À revoir »
- Paquet de révision automatique des cartes non maîtrisées

### Entraînement QCM
- Questions regroupées par thème, avec **indice et explication** après chaque réponse
- Série de bonnes réponses (streak) et score final
- Mode **« Rejouer mes erreurs »** pour cibler les lacunes

### Études de cas
- Énoncé réaliste, règles de gestion à respecter, puis **analyse** et **implémentation**
- Éditeur de code intégré (numérotation des lignes, indentation, brouillon sauvegardé automatiquement)
- Choix du langage : Java, C++ ou Python
- **Vérification des éléments clés** : repérage de mots-clés dans le code produit
- Solution de référence et barème pour l'auto-évaluation

### Défi chronométré
- **Partie 1** : 20 QCM tirés de l'ensemble des thèmes (10 points)
- **Partie 2** : étude de cas, analyse (3 points) puis implémentation (7 points)
- Durée au choix : **60 / 90 / 120 minutes**, chrono visible en permanence
- Questions à marquer pour y revenir
- **Reprise possible** après interruption, le chrono continue
- Corrigé détaillé à la fin

### Confort d'utilisation
- **Palette de recherche globale** (`Ctrl/Cmd + K`) : fiches, cartes, questions, cas
- Thème clair / sombre
- Responsive : mobile, tablette, desktop
- Fond animé désactivé automatiquement si `prefers-reduced-motion` est activé
- Notifications discrètes, animations de réussite

---

## Démarrage rapide

### Option 1 : en local

```bash
git clone https://github.com/Samah-boudallaa/objectarium.git
cd objectarium
```

Ouvrir ensuite `index.html` dans le navigateur (double-clic).

### Option 2 : avec un petit serveur local

```bash
# Python
python -m http.server 8000

# ou Node.js
npx serve .
```

Puis aller sur `http://localhost:8000`.

### Option 3 : GitHub Pages

1. `Settings` → `Pages`
2. Source : **Deploy from a branch** → `main` / `/ (root)`
3. Le site est publié sur `https://samah-boudallaa.github.io/objectarium/`

---

## Raccourcis clavier

| Contexte | Touche | Action |
|---|---|---|
| Global | `Ctrl/Cmd + K` | Ouvrir la recherche globale |
| Recherche | `↑` `↓` / `Entrée` / `Échap` | Naviguer / ouvrir / fermer |
| Flashcards | `Espace` | Retourner la carte |
| Flashcards | `→` | « Je sais » |
| Flashcards | `←` | « À revoir » |
| QCM | `1` à `4` | Choisir une réponse |
| QCM | `Entrée` | Question suivante |

---

## Architecture

Tout tient dans **un seul fichier** `index.html`, organisé en trois blocs :

```
index.html
├── <style>     Thème (variables CSS clair/sombre), grille, composants, animations
├── <body>      Pages : home · recap · cards · qcm · cases · exam
└── <script>    Données + logique
     ├── Données    Q (questions) · F (flashcards) · CASES (études de cas)
     ├── État       S  →  sauvegarde / restauration via localStorage
     ├── Modules    deck · qz · cs · ex   (cartes, QCM, cas, défi)
     └── Outils     editor · palette de recherche · confettis · fond animé
```

**Choix techniques**

- **Vanilla JS** : aucune dépendance, aucun bundler, aucun risque de lien mort
- **Variables CSS** et `color-mix()` pour un thème clair/sombre cohérent
- **`localStorage`** pour la persistance (progression, brouillons, défi en cours)
- Données séparées de la logique pour faciliter l'enrichissement du contenu

---

## Personnalisation

Le contenu est piloté par trois tableaux JavaScript en tête du script.

### Ajouter une question

```js
// [thème, énoncé, [réponses…], explication]
["2.4", "Quel est le rôle d'un membre statique ?",
  ["Être partagé par toutes les instances",
   "Être propre à chaque objet",
   "Remplacer le constructeur",
   "Empêcher l'héritage"],
  "Un membre de classe existe une seule fois, indépendamment des objets."],
```

> La première réponse du tableau est la bonne ; l'ordre est mélangé à l'affichage.

### Ajouter une flashcard

```js
["Encapsulation", "Masquer l'état interne et n'exposer qu'une interface contrôlée."],
```

### Ajouter une étude de cas

Dupliquer un objet de `CASES` et renseigner l'identifiant, le titre, l'énoncé, les règles de gestion, les pistes d'analyse et la solution de référence pour chaque langage.

---

## Données et confidentialité

- Aucune donnée n'est envoyée sur un serveur : **tout reste dans le navigateur**
- Pas de cookies, pas de traceurs, pas d'analytics
- La progression est liée à l'appareil et au navigateur utilisés

**Réinitialiser la progression** : bouton « Tout recommencer » dans l'interface, ou via la console :

```js
localStorage.removeItem('objectarium')
```

---

## Roadmap

- [ ] Export / import de la progression (JSON)
- [ ] Mode PWA (installation sur mobile)
- [ ] Nouveaux thèmes : interfaces, classes abstraites, composition vs héritage
- [ ] Patrons de conception (Singleton, Factory, Observer…)
- [ ] Statistiques détaillées par thème
- [ ] Internationalisation (EN)

Les idées et suggestions sont les bienvenues.

---

## Contribuer

1. Forker le dépôt
2. Créer une branche : `git checkout -b feature/ma-contribution`
3. Commit : `git commit -m "feat: ma contribution"`
4. Push puis ouvrir une **Pull Request**

Pour le contenu pédagogique (questions, cartes, cas), merci de garder un énoncé clair, une seule bonne réponse et une explication courte.

---

## Auteure

**Samah Boudallaa**
[@Samah-boudallaa](https://github.com/Samah-boudallaa)

---

## Licence

Distribué sous licence **MIT**. Voir le fichier [`LICENSE`](LICENSE).

<div align="center">

Si ce projet t'est utile, pense à laisser une étoile sur le dépôt.

</div>

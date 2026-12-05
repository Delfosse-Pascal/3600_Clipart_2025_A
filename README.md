# 3600 Clipart 2025 A — Site statique hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 3600_Clipart_2025_A »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/3600_Clipart_2025_A/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 2 · sous-dossiers (non versionnés) : 2 |
| `image/` | sous-dossiers (non versionnés) : 60 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Collection de cliparts de Pascal Delfosse, navigable hors-ligne depuis le système de fichiers local.

## Ouverture locale

Double-cliquez sur `index.html` à la racine. Aucune installation requise. Fonctionne sans accès Internet.

## Arborescence

```
/
├── index.html                ← Accueil racine (page 1 sur 2)
├── page-2.html               ← Accueil page 2
├── image/
│   ├── Clipart_001/
│   │   ├── index.html        ← Galerie page 1/2 (50 images)
│   │   ├── page-2.html       ← Galerie page 2/2 (10 images)
│   │   ├── 01.png … 60.png
│   ├── Clipart_002/ … Clipart_060/  (même structure)
├── musique/
│   ├── index.html            ← Lecteur de musique (7 pistes)
│   └── Musique (1).mp3 … Musique (7).mp3
└── README.md
```

- **61 collections** (60 dossiers Clipart + 1 musique)
- **3607 médias** indexés (3600 PNG + 7 MP3)
- **123 pages HTML** générées
- Pagination automatique à 50 éléments par page

## Fonctionnalités

### Trois menus en haut de chaque page (centrés)

1. **Menu principal** — 11 liens vers le site Pascal Delfosse (filedn.eu) : Accueil, Menu Rapide, Aleatoire, Mes Bannieres, Musique Pascal, Menu Sociaux, Mon Arts, Video en ligne, Clips Video, Folie De Pascal, Illution Optique.
2. **Menu social** — Pinterest, Flickr, Tumblr, X, YouTube.
3. **Barre d'outils** — 4 boutons :
   - **Musique** : ouvre `/musique/index.html` dans une fenêtre séparée 480×380 (lecteur persistant entre pages).
   - **Police** : cycle 5 polices (Special Elite, Courier, Georgia, Trebuchet, Verdana). Persistance via `localStorage["font-idx"]`.
   - **Accueil** : retour à la racine.
   - **Clair/Sombre** : bascule thème, persiste via `localStorage["theme"]`.

### Galeries

- Grille adaptative responsive.
- **Lightbox** : clic sur une image → plein écran. Échap ferme. Flèches gauche/droite naviguent.
- Lecteurs HTML5 natifs pour audio (et vidéo si présente) avec `preload="none"`.
- Pagination « Précédent / 1 / 2 / … / Suivant » au bas de chaque galerie longue.

### Variation visuelle

Chaque dossier reçoit une **palette** (parmi 8 : lagon, sable, ocean, couchant, palmier, corail, menthe, abricot) et une **forme de tuile** (parmi 8 : circle, hex, diamond, trap, rect, square, blob, arch). Le choix est déterministe par hash du nom de dossier — la régénération produit la même variation.

## Ressources externes

Le site charge en bonus les CSS/JS du site Pascal Delfosse (`filedn.eu/.../Site_Web/style.css`, `basedusite.css`, `script.js`) avec `onerror="this.remove()"`. **Hors-ligne, ces ressources échouent silencieusement** sans casser la mise en page : tout le CSS et le JS nécessaires sont inlinés dans chaque page HTML.

`menu.js` distant est volontairement exclu (il écrasait l'en-tête via `innerHTML +=`). Le menu principal est reproduit en HTML inline (voir §8.1 du cahier des charges).

## Table de mapping du menu principal

Vérifiée pré-flight le 2026-05-31 contre `filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index_links.js`.

| # | Label | URL | Statut HTTP | Source |
|---|-------|-----|------|--------|
| 1 | Accueil | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html` | 200 | racine |
| 2 | Menu Rapide | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html` | 200 | fallback racine (aucun équivalent) |
| 3 | Aleatoire | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/sitealeatoire/index.html` | 200 | index_links.js |
| 4 | Mes Bannieres | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Bannieres_De_Pascal/index.html` | 200 | index_links.js |
| 5 | Musique Pascal | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/La_Musique_Libre/index.html` | 200 | index_links.js |
| 6 | Menu Sociaux | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/menusociaux/index.html` | 200 | index_links.js |
| 7 | Mon Arts | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Toiles_De_Pascal/index.html` | 200 | index_links.js |
| 8 | Video en ligne | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Video_En_Ligne/index.html` | 200 | index_links.js |
| 9 | Clips Video | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/clipenligne/index.html` | 200 | index_links.js |
| 10 | Folie De Pascal | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Index_De_Folie_De_Pascal/index.html` | 200 | index_links.js |
| 11 | Illution Optique | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/300_illusions_Optiques/index.html` | 200 | index_links.js |

11/11 raccordées.

## Récapitulatif chiffré

- Pages HTML produites : **123**
- Médias indexés : **3607** (3600 PNG + 7 MP3)
- Collections : **61** (60 dossiers Clipart + 1 musique)
- Menu principal : **11/11 entrées validées HTTP 200**
- Liens internes cassés : **0**
- Pages orphelines : **0**
- Idempotence : **vérifiée** (2 passes successives, sortie byte-identique)

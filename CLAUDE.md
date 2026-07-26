# CLAUDE.md

Guide de référence pour les assistants IA travaillant sur ce dépôt.

## Vue d'ensemble

**ASFORD Talent Hub** est une maquette de site web (marketplace) mettant en relation
des experts tech africains certifiés par ASFORD Academy avec des entreprises.
Deux audiences : les **entreprises** (qui publient des missions) et les **talents**
(qui créent un profil d'expert).

Langue de l'interface : **français**. Devise affichée : **FCFA**. Les personas et
localisations sont ouest-africains (Dakar, Accra, Abidjan, Lomé, Bamako, Cotonou).

## Nature du projet — à lire avant toute modification

C'est un **site statique en HTML pur**, sans aucun outillage :

- Pas de `package.json`, pas de `node_modules`, pas de bundler, pas de framework.
- Pas de build, pas de tests, pas de linter, pas de CI.
- Pas de fichier `.css` ou `.js` externe : **tout le CSS est inline dans un `<style>`
  dans le `<head>` de chaque page**, et le peu de JS est dans un `<script>` en fin de `<body>`.
- Seule dépendance externe : Google Fonts (Plus Jakarta Sans + Inter), via `<link>`.
- Aucun backend : les formulaires ne soumettent rien, les liens « Se connecter » et la
  pagination pointent vers `#`.

**Pour prévisualiser** : ouvrir le fichier `.html` directement dans un navigateur, ou
servir le dossier (`python3 -m http.server 8000`). Rien à installer, rien à compiler.

## Structure des fichiers

Toutes les pages sont à la racine, nommées en français, et se lient entre elles par
chemin relatif (`href="parcourir-experts.html"`).

| Fichier | Rôle | Contenu clé |
|---|---|---|
| `index.html` | Accueil | Hero « split » (moitié entreprise indigo / moitié talent ambre), bandeau de chiffres, grille de 6 catégories |
| `parcourir-experts.html` | Annuaire | Barre de filtres (recherche + 4 `<select>`), grille de 6 cartes expert, pagination |
| `profil-expert.html` | Fiche expert | Profil détaillé statique d'Aïcha Diallo (fil d'Ariane, en-tête, corps + sidebar) |
| `publier-mission.html` | Formulaire entreprise | Formulaire de dépôt de mission (grille `1fr 360px` : formulaire + sidebar d'aide) |
| `devenir-expert.html` | Recrutement talents | Hero, stats, avantages, étapes, critères, formulaire de candidature |
| `comment-ca-marche.html` | Explications | Onglets entreprise/talent, étapes, détails, FAQ dépliante |

## Conventions de code

### Organisation du `<style>`

Chaque page suit le même squelette, dans cet ordre :

1. Reset : `*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }`
2. Bloc `:root` avec les variables de design (voir ci-dessous)
3. `body { font-family: var(--body); color: var(--text-900); background: #fff; line-height: 1; }`
4. Sections délimitées par des commentaires en majuscules : `/* ---- NAV ---- */`,
   `/* ---- HERO ---- */`, … puis toujours `/* ---- FOOTER ---- */` et
   `/* ---- RESPONSIVE ---- */` en dernier.

Respecter ce découpage et ce style de commentaire lors de l'ajout d'une section.

### Design tokens (`:root`)

Les couleurs sont écrites en **`oklch()`**, pas en hex ni en rgb. Ne pas introduire
de hex hors `#fff` (déjà utilisé pour les fonds blancs).

```css
--indigo-900 … --indigo-100  /* oklch(…% … 262) — teinte principale, marque */
--amber, --amber-dark, --amber-text, --amber-100  /* oklch(…% … 75) — accent, côté talent */
--green, --green-100, --green-text  /* oklch(…% … 155) — badges « Disponible » */
--text-900 / --text-700 / --text-500 / --text-400  /* échelle typographique */
--border, --border-dark
--bg          /* oklch(98% 0.008 85) — fond crème des bandeaux */
--heading     /* 'Plus Jakarta Sans', sans-serif */
--body        /* 'Inter', sans-serif */
```

**Important** : chaque page redéfinit son propre `:root` et n'y met que les variables
dont elle a besoin. Les jeux diffèrent donc légèrement (`--green-*` n'existe que sur
`parcourir-experts`, `profil-expert`, `devenir-expert` ; `--indigo-900` seulement sur
`index`). Avant d'utiliser une variable dans une page, **vérifier qu'elle y est
déclarée** — sinon l'ajouter au `:root` de cette page.

### Typographie

Utiliser la propriété raccourcie `font:` plutôt que des déclarations séparées :

```css
.card-name { font: 700 15px/1.2 var(--heading); }
.card-role { font: 400 13px var(--body); }
```

Règle : `var(--heading)` pour les titres, boutons, pills et libellés ; `var(--body)`
pour le texte courant.

### Composants partagés

Ces classes existent (dupliquées) sur plusieurs pages et doivent garder le même rendu :

- **Nav** : `nav > .logo (.logo-icon > .logo-dot) + .nav-links + .nav-actions + .nav-burger`.
  Le lien de la page courante porte `class="active"`.
- **Boutons** : `.btn` (base) + variante `.btn-indigo` / `.btn-amber` / `.btn-ghost` /
  `.btn-dark` / `.btn-outline`. Effet de survol commun : `filter: brightness(0.93)`.
- **Cartes** : bordure `1px solid var(--border-dark)`, `border-radius` 12–14px, et au
  survol `box-shadow: 0 …px …px rgba(16,20,50,.08~.09)` + `border-color` éclaircie.
- **Pills / badges** : `border-radius: 999px`, fond en variante `-100` de la teinte.
- **Étoile de notation** : pas d'icône, un carré coloré + `clip-path: polygon(…)`.
- **Photos** : pas de fichiers image dans le dépôt. Les avatars sont des
  `repeating-linear-gradient(135deg, …)` sur `.card-photo`, avec les modificateurs
  `.amber`, `.teal`, `.rose`, `.sage`, `.violet`.
- **Icônes** : SVG inline uniquement (`viewBox="0 0 18 18"` pour les icônes de
  catégorie), avec la couleur écrite en dur dans `stroke`/`fill`.
- **Footer** : `<footer>` avec `.footer-brand` + `.footer-copy`.

### Responsive

Mobile-first non appliqué : le style de base est desktop, les `@media (max-width: …)`
en fin de feuille adaptent. Les points de rupture ne sont **pas harmonisés** entre les
pages (`900px`, `960px`, `768px`, plus un palier `480px`/`560px` sur certaines). Suivre
le point de rupture déjà en place dans la page modifiée plutôt que d'en inventer un.

Comportement mobile constant : `nav-links` et `nav-actions` passent en `display: none`,
`.nav-burger` en `display: flex`, les padding horizontaux passent de `48px` à `20px`,
et les grilles multi-colonnes retombent en 2 puis 1 colonne.

### JavaScript

Volontairement minimal, vanilla, sans dépendance. Deux styles cohabitent :

- **Handlers `onclick` inline** dans le HTML, appelant une fonction globale définie dans
  le `<script>` final : `switchTab(tab, btn)` et `toggleFaq(el)` sur `comment-ca-marche.html`,
  `selectRadio(el)` sur `publier-mission.html`.
- **`addEventListener`** sur un élément récupéré par `id` : le burger de `devenir-expert.html`.

Le pattern d'état est toujours le même : retirer une classe (`active`, `selected`, `open`)
de tous les éléments du groupe via `querySelectorAll(...).forEach(...)`, puis l'ajouter à
l'élément ciblé. Les formulaires sont neutralisés par `onsubmit="return false;"`.

## Incohérences connues

Elles sont réelles dans le code actuel. Ne pas les « corriger » au passage sans que ce
soit demandé, mais en tenir compte :

1. **Menu mobile** : seul `index.html` possède un vrai panneau `.nav-mobile` (ouvert par
   un `onclick` inline). `devenir-expert.html` bascule `.open` sur `.nav-links`.
   Sur `parcourir-experts.html`, `profil-expert.html`, `publier-mission.html` et
   `comment-ca-marche.html`, le bouton burger est présent mais **sans aucun code** : il
   ne fait rien.
2. **Footer de `devenir-expert.html`** : divergent — « © 2024 ASFORD Talent Hub. Tous
   droits réservés. » + `.footer-links`, alors que les 5 autres pages affichent
   « © 2026 ASFORD Academy — Bridging African tech talent… » avec `.footer-brand`.
3. **Nav de `profil-expert.html`** : liens pointant vers `#` au lieu des vraies pages,
   pas d'entrée « Devenir expert », pas de `.nav-actions` ni de lien « Se connecter ».
4. **Nav de `devenir-expert.html`** : « Publier une mission » apparaît deux fois (dans
   `.nav-links` et dans `.nav-actions`).
5. **Chiffres non alignés** : `index.html` annonce « 500+ experts certifiés » quand
   `parcourir-experts.html` en annonce 537 ; la somme des compteurs par catégorie de
   l'accueil vaut 626.

## Modifier ce code

- **Toute modification visuelle doit être répétée dans chaque page concernée**, puisque
  le CSS est dupliqué. Un changement de nav ou de footer touche potentiellement 6 fichiers.
- Garder les libellés, la ponctuation française (espaces avant `?`/`!`/`:`, virgule
  décimale : `4,9`) et l'écriture inclusive déjà présente (`Diplômé·e`, `expert·e`).
- Conserver les montants en FCFA et les localisations ouest-africaines pour les données
  de démonstration.
- Indentation : 2 espaces. Encodage UTF-8, `<html lang="fr">`.
- Les titres suivent le format `Page | ASFORD Talent Hub` (sauf l'accueil, qui porte une
  accroche complète).

## Git

- Branche par défaut : `main`.
- Développer sur une branche dédiée, puis `git push -u origin <branche>`.
- Ne pas ouvrir de pull request sans demande explicite.

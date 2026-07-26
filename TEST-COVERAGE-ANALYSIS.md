# Analyse de la couverture de tests — ASFORD Talent Hub

## 1. État des lieux : couverture de 0 %

| Indicateur | Valeur |
| --- | --- |
| Fichiers versionnés | 6 (tous en `.html`) |
| Lignes au total | 3 747 |
| Fichiers de test | 0 |
| Lanceur de tests / `package.json` | aucun |
| Configuration d'intégration continue | aucune |
| Configuration de lint / formatage | aucune |

Le projet se compose de six pages statiques autonomes, dont tout le CSS et le JS
sont intégrés en ligne. Il n'y a ni étape de build, ni manifeste de dépendances,
ni vérification automatisée d'aucune sorte. Toute régression n'est aujourd'hui
détectée qu'en naviguant manuellement sur le site.

## 2. Ce qu'il y a à tester

Bien que le code soit peu volumineux, il n'est pas dépourvu de comportement.
La surface testable :

**JavaScript (~20 lignes, 3 blocs `<script>` en ligne + 6 attributs de gestion d'événements)**

| Comportement | Emplacement |
| --- | --- |
| `switchTab(tab, btn)` — bascule entre onglets | `comment-ca-marche.html:414` |
| `toggleFaq(el)` — accordéon de la FAQ | `comment-ca-marche.html:589` |
| `selectRadio(el)` — cartes radio du mode de travail | `publier-mission.html:482` |
| Compteur de caractères de la description | `publier-mission.html:427` |
| Bascule du menu mobile (`.nav-mobile`) | `index.html:356` |
| Bascule du menu mobile (`#burger`/`#navLinks`) | `devenir-expert.html:781` |

**Surface structurelle** : 6 pages partageant navigation et pied de page,
6 cibles de liens internes, un formulaire de mission à 14 champs, et des points
de rupture responsive en largeur mobile.

## 3. Anomalies relevées pendant l'analyse

Les points suivants ont été confirmés en pilotant les pages dans Chromium sans
interface graphique. Ils figurent ici parce qu'ils constituent la preuve directe
des manques de couverture : chacun serait détecté à peu de frais par un test, et
passe aujourd'hui inaperçu jusqu'en production.

### 3.1 La navigation mobile est totalement inopérante sur 4 pages sur 6 (sévérité élevée)

En largeur mobile, chaque page masque `.nav-links` / `.nav-actions` et affiche
`.nav-burger` (`display: flex`). Mais seules deux pages branchent réellement le
bouton :

Mesures effectuées en 390×844, en comptant les liens de navigation visibles
avant → après un clic sur le bouton burger :

```
index.html               burger=affiché   1 -> 6   fonctionne (bascule .nav-mobile)
devenir-expert.html      burger=affiché   2 -> 6   fonctionne (#burger/#navLinks)
comment-ca-marche.html   burger=affiché   1 -> 1   INOPÉRANT
parcourir-experts.html   burger=affiché   1 -> 1   INOPÉRANT
profil-expert.html       burger=affiché   2 -> 2   INOPÉRANT
publier-mission.html     burger=affiché   1 -> 1   INOPÉRANT
```

Sur ces quatre pages, le bouton s'affiche, se laisse cliquer et ne produit
aucun effet : il n'y a ni gestionnaire d'événement, ni menu mobile à faire
apparaître. Les visiteurs sur mobile ne peuvent pas quitter la page. À noter
également : les deux pages fonctionnelles reposent sur *deux implémentations
différentes*, ce qui explique que les quatre autres soient passées à travers.

### 3.2 Le compteur de caractères affiche l'unité en double (sévérité faible, visible par l'utilisateur)

`publier-mission.html:427-428` :

```html
<textarea id="desc" oninput="document.getElementById('char-count').textContent = this.value.length + ' caractères'"></textarea>
<div class="char-count"><span id="char-count">0</span> caractères</div>
```

Le gestionnaire écrit l'unité dans le `<span>`, alors que le `<div>` qui
l'entoure la fournit déjà. La saisie de 5 caractères produit :

```
"5 caractères caractères"
```

### 3.3 Deux contrôles sont inutilisables au clavier (sévérité moyenne)

- Les en-têtes de FAQ sont des `<div class="faq-q" onclick=...>` — `tagName=DIV`,
  sans `tabindex` ni `role`. Ils ne peuvent être ni atteints ni activés au clavier.
- Les boutons radio du mode de travail sont des `<label>` stylés qui enveloppent
  un `.radio-card input { display: none; }`. Le champ étant calculé en
  `display: none`, un appel à `.focus()` ne le rend pas actif : il est
  inaccessible au clavier et invisible pour les technologies d'assistance.

### 3.4 Sémantique de formulaire incomplète

`publier-mission.html` ne comporte **aucun** attribut `required`, et seulement
9 `label[for=]` pour 14 champs. Le formulaire étant déclaré
`<form onsubmit="return false;">`, rien n'est ni validé ni soumis. Les onglets
ne portent par ailleurs ni `role="tab"` ni `aria-selected` (mesuré : 2
`.tab-btn`, 0 possédant l'un ou l'autre attribut).

## 4. Axes d'amélioration proposés, par ordre de priorité

### P1 — Invariants structurels inter-pages (meilleur rapport effort/bénéfice)

Un unique test paramétré parcourant les six pages couvre à lui seul toute la
catégorie d'anomalies du §3.1. Assertions :

- Si `.nav-burger` est visible en largeur mobile, un clic doit augmenter le
  nombre de liens de navigation visibles.
- Chaque page expose les mêmes destinations de navigation et un pied de page.
- Aucune erreur `pageerror` au chargement ni lors de l'interaction avec les
  contrôles principaux.

Cela représente une trentaine de lignes de test et aurait détecté une anomalie
touchant les deux tiers du site.

### P2 — Comportements JavaScript interactifs

Tests unitaires / DOM pour les six comportements du §2, aujourd'hui tous
dépourvus de couverture :

- `switchTab` — le bon panneau *et* le bon panneau de détail deviennent actifs,
  le précédent est désactivé ; se prémunir d'une cible `panel-*`/`details-*`
  manquante (une `TypeError` sur `null` serait actuellement levée).
- `toggleFaq` — ouverture et fermeture ; absence d'interférence entre éléments.
- `selectRadio` — il existe toujours exactement une `.radio-card.selected`, et
  l'état `input:checked` sous-jacent correspond bien à la carte mise en avant.
- Compteur de caractères — vérifier la chaîne réellement affichée, ce qui
  verrouille le §3.2.

### P3 — Validation du formulaire de mission

Il s'agit autant d'un manque de spécification que d'un manque de tests : il n'y
a pas encore de validation à tester. Il faut d'abord arrêter les règles (champs
obligatoires, budget min ≤ max, budget numérique, bornes de longueur de la
description), puis écrire les tests en parallèle. À couvrir : soumission à vide,
inversion des budgets, budget non numérique, catégorie/secteur laissés sur
l'option de remplacement désactivée.

### P4 — Intégrité des liens

Vérifier que chaque `href` interne pointe vers un fichier présent dans le dépôt.
Signaler également le lien de remplacement `href="#"` sur « Se connecter »,
présent sur toutes les pages, afin qu'il soit suivi plutôt qu'oublié.

### P5 — Accessibilité

Une passe automatisée (par exemple `axe-core` via Playwright) sur les six pages,
complétée par des tests clavier explicites pour le §3.3 : atteindre chaque
contrôle interactif par tabulation et l'activer avec Entrée/Espace. Vérifier
aussi que les onglets exposent `role="tab"` + `aria-selected`, et le bouton
burger `aria-expanded`.

### P6 — Régression responsive / visuelle

Captures de référence à environ 390 px, 768 px et 1280 px pour chaque page. Peu
coûteux pour un site vitrine statique, et efficace pour détecter les ruptures de
mise en page dans le CSS intégré.

## 5. Outillage suggéré

Minimal et proportionné à un site statique :

- `package.json` + **Playwright Test** — couvre directement P1, P4, P5 et P6, et
  peut couvrir P2/P3 en pilotant les pages réelles, ce qui évite un second
  framework et toute extraction du JS intégré.
- Un workflow GitHub Actions exécutant la suite sur les pull requests. Chromium
  est déjà disponible dans cet environnement.
- Éventuellement `html-validate` pour le lint du balisage et `axe-core` pour P5.

## 6. Enchaînement recommandé

1. Corriger le §3.1 (navigation mobile inopérante) — unifier les deux
   implémentations divergentes en un seul motif partagé, puis ajouter le test P1
   qui le verrouille.
2. Ajouter P1 + P4 (tests structurels et de liens) — meilleure couverture par
   ligne de test écrite.
3. Corriger le §3.2 et ajouter les tests de comportement P2.
4. Définir et implémenter la validation du formulaire avec les tests P3.
5. Ajouter enfin l'accessibilité P5 et les références visuelles P6.

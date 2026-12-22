# Design system d'Assiette

Source : maquette Figma « App » (sections *Light Mode*, *Dark Mode* et *Reglage current*).
Tout vit dans `index.html` (CSS en tête, objet `UI` dans le JS). **Avant de créer un style, réutiliser un composant ci-dessous.**

## Tokens (`:root`, clair + sombre)

| Rôle | Tokens |
|---|---|
| Fonds | `--bg-img` (dégradé), `--page`, `--surface` (opaque), `--sheet`, `--glass` (carte), `--glass-bar` (onglets), `--inset` (bloc dans une carte) |
| Textes | `--title`, `--ink`, `--ink2`, `--muted` |
| Traits | `--outline` (contour de champ), `--axis`, `--grid`, `--glass-edge` |
| Actions | `--btn` / `--btn-on` / `--btn-edge`, `--accent` (liens, focus de champ), `--sel` / `--sel-edge` (sélection), `--focus` |
| Séries | `--prot`, `--gluc`, `--lip` : réservés aux macros, en pastille ou en barre, **jamais en couleur de texte** |
| États | `--goodtext`, `--warn`, `--critical` (texte), `--danger` (fond) |

Jamais de couleur en dur ; toute nouvelle couleur = un token défini dans les DEUX thèmes.
Police : Manrope, embarquée (`fonts/`, licence OFL) — aucun appel à un serveur tiers.

## Composants

| Composant | Utilisation |
|---|---|
| En-tête de page | `.topbar` (racine), `.topbar.back` + `.iconbtn` (sous-page) |
| Carte | `.card` + `h2` + `.help` ; tuile `.tile` ; bloc encastré `.inset` |
| Carte de menu | `UI.menuCard({ title, data:[{label,value,html,grow}], onclick, id })` |
| Bouton | `.btn` (principal), `.btn.sec` (contour), `.btn.ghost` (texte), `.btn.danger` |
| Puces | `.chips > .chip(.on)` ; sélecteur segmenté (2 à 4 choix) : `.chips.seg` |
| Champ | `UI.field(label, controlHTML, unité)` ou `fieldset.tf > legend + input/select/textarea` avec `aria-label` |
| Étiquette | `UI.tag(texte, "strava"\|"withings")` |
| Icône | `UI.icon(nom)` : SVG de `icons/`, teinté par la couleur du texte. Nouvelle icône = fichier + classe `.ic-nom` + `ASSETS` de `sw.js` |
| Feuille | `.sheet` + bouton `.grab` ; `openSheet()` / `closeSheets()` gèrent focus et `inert` |
| Sous-page de réglages | `<section class="subpage" data-sub="x">` + une entrée dans `renderSettingsMenu()` ; `openSettings("x")` |

## Fonds

`img/bg-light.webp` et `img/bg-dark.webp` sont le dégradé maillé de Figma, calculé avec les formules et
paramètres de son shader (statique) : pas de WebGPU ni de dépendance à charger sur le téléphone.

## Accessibilité (WCAG 2.2 AA)

- Texte ≥ 4,5:1 sur la zone la plus défavorable du dégradé ; contours de champ et sélection ≥ 3:1.
- Certaines couleurs de la maquette ont été foncées ou éclaircies pour cela (sous-titres, valeurs, « Strava », onglet actif, liens).
- Cibles ≥ 24×24 px (boutons principaux : 40 px). Zoom autorisé, mise en page valable dès 320 px.
- `aria-pressed` des puces est synchronisé automatiquement avec la classe `.on` (`data-action` pour une puce qui n'est pas un choix).
- Tout champ a un nom accessible ; tout bouton-icône a un `aria-label`. Pas d'information portée par la seule couleur.
- Animations coupées si `prefers-reduced-motion`, surfaces opaques si `prefers-contrast: more`.

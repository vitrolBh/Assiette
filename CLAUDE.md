# Assiette — suivi des calories et macronutriments

App web mobile-first (PWA) en **français**, 100 % statique, hébergée sur GitHub Pages :
https://vitrolbh.github.io/Assiette/

## Architecture

- **`index.html`** — TOUTE l'app (HTML + CSS + JS vanilla, zéro framework, zéro build).
  Sections du fichier, dans l'ordre : tokens CSS → layout → pages (Accueil, Journal,
  Tendances, Réglages) → sheets (ajout repas, analyse IA, manuel, check-in) → JS
  (état/stockage → objectifs → navigation → rendus → ajout repas → API Claude →
  tendances/graphes SVG → réglages → import/export → init).
- **`sw.js`** — service worker (cache offline). ⚠️ **À chaque livraison,
  incrémenter `APP_VERSION` (dans `index.html`) et la constante `CACHE`
  (dans `sw.js`) en même temps** (`assiette-v1` → `assiette-v2`, …) —
  sinon les utilisateurs gardent l'ancienne version.
- `icons/`, `fonts/`, `img/` — SVG de la maquette, police Manrope, fonds. Tout nouveau fichier doit être
  ajouté à `ASSETS` dans `sw.js` (sinon absent hors ligne).
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — PWA.

## Données (localStorage, clé `assiette_v1`)

```js
{
  settings: { apiKey, model, goals: { mode: "manual"|"profile"|"default",
              manual:{kcal,prot,gluc,lip}, profile:{sexe,age,taille,poids,act,obj},
              ai: null | {kcal,prot,gluc,lip,explication,date,profil} },
              withings: null | {access,refresh,expiresAt,userid,lastSync},
              strava:   null | {access,refresh,expiresAt,athleteId,lastSync} },
  meals: [ { id, date:"YYYY-MM-DD", time:"HH:MM", type, source, name,
             kcal, prot, gluc, lip, ingredients[], thumb } ],
  days:  { "YYYY-MM-DD": { poids, poidsSrc:"manuel"|"withings", pas, kcalOut, exercice } },
  favorites: [ { id, name, kcal, prot, gluc, lip, ingredients[], thumb } ],
  workouts:  { "<id Strava>": { id, date, debut, type, nom, duree_min, distance_km, denivele_m,
               kcal, fc_moy, fc_max, relative_effort, rpe, rpeSrc:"strava"|"app"|null,
               notes, source:"strava", syncedAt } },
  plan:      { "<semaine ISO>": { aucunPlan, source, seances[] } }
}
```
(Détail complet des modules Entraînement / Coach : `ENTRAINEMENT.md`, `COACH.md`.)

- Les données ne quittent JAMAIS l'appareil, sauf : appels à l'API Anthropic (repas, coach,
  plan, analyses, calcul des objectifs) et échange de tokens OAuth / relais d'API avec le Worker Cloudflare
  `assiette-withings` pour Withings et Strava (voir `WITHINGS.md`) — le Worker ne stocke
  rien, les tokens restent en localStorage.
- Ne jamais logger ni exposer `settings.apiKey` ni les tokens Withings / Strava. Ne rien envoyer
  vers d'autres serveurs.
- `days[d].poidsSrc` distingue une pesée saisie à la main ("manuel", prioritaire, jamais
  écrasée par une sync) d'une pesée importée automatiquement ("withings").
- Même logique pour `workouts[id].rpeSrc` : un RPE saisi dans l'app ("app") n'est pas
  écrasé par la sync auto ; seul « Récupérer le RPE depuis Strava » (resync d'une séance) le force.
- Sync Strava : relit toujours les 7 derniers jours (`STRAVA_LOOKBACK_S`) et ne redemande le
  détail que pour les séances nouvelles ou sans RPE. Ne déconnecter Strava que sur une vraie
  erreur d'autorisation (pas sur un quota 429 ou une erreur réseau).
- Si le schéma évolue : écrire une migration depuis `assiette_v1` (ne pas perdre les données).

## API Claude (analyse des repas)

- `fetch` direct vers `https://api.anthropic.com/v1/messages` avec les en-têtes
  `x-api-key`, `anthropic-version: 2023-06-01` et
  `anthropic-dangerous-direct-browser-access: true` (requis en navigateur).
- Tous les appels passent par `claudeRequest()` (modèles : `MODEL_DEFAULT` = Sonnet 5.5,
  `MODEL_FAST` = Haiku 5.5 ; `MODEL_MIGRATE` convertit les anciens identifiants retirés).
  Les modèles 5.5 réfléchissent toujours : régler `effort` et garder un `max_tokens` large,
  lire les blocs `type:"text"` (jamais `content[0]`), gérer `stop_reason:"refusal"`.
- Le modèle répond en JSON strict (plat, ingrédients, total, confiance, questions[]) —
  voir `SYS_PROMPT`. La conversation est conservée dans `state.add.convo` pour les
  tours de clarification.

- Objectifs « Calculer par IA » (`mode:"profile"`) : `calcGoalsAI()` ; sans résultat `goals.ai`, repli sur la formule
  `formulaGoals()`. Garde-fous locaux dans `parseGoalsAI()`. Toute donnée ajoutée à `buildGoalsContext()` doit être
  annoncée dans le texte sous le bouton.

## Design

- **`DESIGN.md` = catalogue des composants réutilisables et règles WCAG 2.2 AA. Le lire avant toute modif d'UI**
  et réutiliser `UI.*` / les classes existantes plutôt que des styles inline.
- Réglages = un menu + des sous-pages : `openSettings("goals"|"sport"|"coach"|"ai"|"data")`.
- Design tokens en variables CSS (`:root` + mode sombre via `prefers-color-scheme`).
- Couleurs des séries : protéines `--prot` (bleu), glucides `--gluc` (orange),
  lipides `--lip` (vert). Ordre fixe, ne pas recycler ces couleurs pour autre chose.
- Graphiques : SVG maison (pas de lib). Grilles fines, barres à bouts arrondis 4px,
  légende dès 2 séries, libellés d'axe en gris `--muted`, `tabular-nums` pour les chiffres.
- Toute l'UI en français, ton simple et direct.
- **#toast** (notifications brèves) : sert UNIQUEMENT aux messages courts (kcal ajoutée, enregistrement OK, erreur). Jamais de contenu interactif (formulaires, sélecteurs). Utiliser les **sheets** pour l'édition inline ou les fenêtres modales.

## Dev & déploiement

- Test local : `python3 -m http.server 8000` puis http://localhost:8000
  (le service worker ne s'active qu'en https ou localhost).
- Déploiement : `git push` sur `main` → GitHub Pages republie automatiquement (~1 min).
- Vérifier sur mobile (viewport 390px) et dans les deux thèmes clair/sombre.

## Roadmap (idées validées avec Ben)

- ✅ Repas favoris (réajout en 1 tap depuis la feuille d'ajout).
- ✅ Sync Withings automatique du poids (OAuth + relais Cloudflare Worker —
  voir `WITHINGS.md` pour l'architecture complète).
- ✅ Sync Strava (séances, calories dépensées, RPE) — voir `ENTRAINEMENT.md`.
- ✅ Saisie repas sur un seul écran : texte + caméra + photothèque + dictée.
- Import Apple Santé pour les pas.
- Rappels, scan code-barres (OpenFoodFacts) : à discuter.

# boutique-react

Mini-boutique en React et TypeScript : catalogue, recherche, filtre par catégorie et panier avec total.

## Lancer le projet

    npm install
    npm run dev

## Comparaison avec l'atelier 1

**Combien de fois écriviez-vous `afficherPanier()` ou `afficherCatalogue()` dans l'atelier 1 ? Et dans l'atelier 2 ?**
Dans l'atelier 1, il fallait appeler `afficherPanier()` après chaque modification du panier (ajout, retrait, démarrage) et réafficher le catalogue à chaque frappe ou changement de catégorie. Dans l'atelier 2, jamais : React réaffiche tout seul quand l'état change.

**Quels fichiers sont identiques dans les deux ateliers ? Pourquoi ?**
`types.ts`, `catalogue.ts`, `outils.ts` et `panier.ts`. Ils contiennent des données et des calculs en TypeScript pur, sans `document`, donc ils fonctionnent avec React sans changement. Seul l'affichage est réécrit.

**Un avantage de React que vous avez ressenti, et une difficulté.**
Avantage : plus besoin de penser à réafficher, le compteur, le total et le catalogue suivent l'état automatiquement. Difficulté : faire passer les fonctions de `App` jusqu'au bouton à travers les props (`App` → `Catalogue` → `CarteProduit`).
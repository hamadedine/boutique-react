# Mini-boutique React
La mini-boutique (catalogue, recherche, filtre, panier) en React et TypeScript.

## Lancer le projet
npm install
npm run dev

## Comparaison des deux ateliers
Appels d'affichage. Atelier 1 : afficherPanier() est appelée 3 fois ; afficherCatalogue() est appelée 1 fois et branchée 2 fois sur des événements. Atelier 2 : aucune, React réaffiche quand l'état change.

Fichiers identiques. types.ts, catalogue.ts, outils.ts et panier.ts : ils ne touchent pas à la page, ce sont des données et des calculs.

Avantage. L'affichage suit automatiquement l'état.
Difficulté Faire passer les fonctions de composant en composant avec les props.

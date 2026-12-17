# LMV-Plans

Gestion des plans techniques et de sécurité incendie du LMV.

Application web autonome (HTML/JavaScript), en français, sans compte utilisateur, sans serveur de traitement et sans envoi des plans vers GitHub. Les fichiers PDF et projets sont lus dans le navigateur local. Les téléchargements servent à conserver l'original et les annotations.

## Utilisation

1. Ouvrir un ou plusieurs PDF locaux (ils seront réunis en un seul projet), ou le plan fictif de démonstration.
2. Choisir un pictogramme (les extincteurs sont distingués par leur agent, avec F001 et un libellé séparé) dans le catalogue et cliquer sur le plan, ou le glisser-déposer.
3. Avec la Main, déplacer le plan à la souris ; la roulette permet de zoomer et Ajuster recentre. En mode Sélection, déplacer les pictogrammes, les redimensionner en millimètres, leur donner un numéro ou les faire pivoter.
4. La légende de la page comptabilise automatiquement les pictogrammes utilisés. Elle peut être déplacée et redimensionnée.
5. Enregistrer un fichier .lmvplans pour conserver le PDF original, les annotations et la bibliothèque d'images personnalisées.
6. Exporter le PDF annoté ; le PDF d'origine reste intact. Le fond PDF n'est pas rasterisé : les pictogrammes et la légende sont ajoutés en calques locaux haute résolution.

Les symboles ISO 7010 sont des reproductions de signes normalisés issues du paquet isosafety de TeX Live, pas une certification du produit ni du plan. Les repères bleus/jaunes/rouges de la catégorie Technique sont des repères graphiques provisoires, à valider avec le conseiller en prévention et la Zone de secours du Brabant wallon ; ceux-ci peuvent être remplacés par des pictogrammes fournis par les services compétents à l'aide du bouton Ajouter.

Le logiciel ne vérifie pas la conformité réglementaire ou la position réelle des équipements. Faire valider les plans par la personne compétente avant affichage ou remise aux secours.

## Dépendances

- PDF.js (Mozilla, Apache 2.0) pour l'affichage PDF.
- pdf-lib (Andrew Dillon, MIT) pour l'export.
- isosafety (BenSt099, LPPL 1.3c), reproductions ISO 7010.
- Aucune police ni bibliothèque n'est chargée depuis un CDN.
- Le logo LMV est fourni par l'utilisateur.

Versions, sources et licences : voir THIRD_PARTY_NOTICES.md. Les fichiers .gz hébergés dans ce dépôt sont décompressés en mémoire par le navigateur.

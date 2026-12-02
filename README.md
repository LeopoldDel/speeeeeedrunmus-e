# Speedrun Musée Paris

Une carte gravée de Paris en 3D pour visiter 40 musées de la capitale : le site calcule des journées de visite réalistes (trajets, temps d'entrée, déjeuner, jours de fermeture), les trace sur la carte et chronomètre chaque journée.

- Carte en 3D dans le style d'un plan ancien : papier, encre, hachures.
- Musées et monuments dessinés un par un : toits à la Mansart avec lucarnes et cheminées, dômes, flèches, colonnades, arcs-boutants de Notre-Dame, verrière et horloges d'Orsay, pavillons du Louvre, Grande Arche évidée.
- Toucher un musée ou un monument le cadre en entier sur la carte.
- Une fiche par musée : description, œuvres à voir, adresse, métro, horaires (y compris quand ils changent le week-end).
- Une fiche pour vingt monuments, ouverte en touchant leur nom sur la carte.

## Lancer le site

Le site est statique : `index.html` et `paris.json` suffisent, sans installation ni compilation.

- En ligne : avec GitHub Pages, branche `main`, dossier racine.
- En local : `python3 -m http.server` dans ce dossier, puis ouvrir `http://localhost:8000` (le fichier `paris.json` est chargé par `fetch`, donc pas d'ouverture directe du fichier).

## Limites à connaître

- Les horaires ont été recoupés en décembre 2026 avec les sites des musées et des offices de tourisme, mais ils changent (jours fériés, travaux, nocturnes) : à revérifier avant de partir. Les durées de visite et les temps de trajet sont des estimations.
- Les hauteurs sont exagérées et les îlots simplifiés ; la proche banlieue est stylisée.
- Musées et monuments partent de leur vrai plan, mais leurs toits, dômes et colonnades sont dessinés de façon évocatrice, sans relevé exact.
- Les musées Zadkine et Fragonard ne sont pas nommés dans les données : leur bâtiment est celui qui se trouve le plus près de l'adresse.

## Données et crédits

`paris.json` est une base dérivée des sources ci-dessous ; elle est mise à disposition sous licence ODbL, comme OpenStreetMap.

- Immeubles, rues, Seine et parcs : © les contributeurs d'OpenStreetMap (ODbL).
- Hauteurs des bâtiments : IGN, BD TOPO (Licence Ouverte 2.0).
- Voies : Ville de Paris. Communes : IGN, Admin Express.
- Données reprises des projets libres tiny-paris (Wozacosta), rues-de-paris (VadimLimousin), paris-master (ineedisfr-hash) et france-geojson (gregoiredavid).
- Rendu : three.js r128 (licence MIT), chargé depuis un CDN.
- Polices : Bricolage Grotesque et Martian Mono (SIL Open Font License), chargées depuis Google Fonts.

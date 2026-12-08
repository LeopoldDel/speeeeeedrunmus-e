# Speedrun Musée Paris

Une carte gravée de Paris en 3D pour visiter 43 musées de la capitale : le site calcule des journées de visite réalistes (trajets, temps d'entrée, déjeuner, jours de fermeture), les trace sur la carte et chronomètre chaque journée.

- Carte en 3D dans le style d'un plan ancien : papier, encre, hachures.
- Musées et monuments dessinés un par un, d'un trait plus fin que le reste de la ville : toits à la Mansart avec lucarnes et cheminées, corniches, portes, dômes, flèches, colonnades, arcs-boutants de Notre-Dame, verrière et horloges d'Orsay, pavillons du Louvre, Grande Arche évidée, groupes sculptés et étoile de l'Arc de triomphe, dômes blancs du Sacré-Cœur.
- Quelques repères en plus : arc du Carrousel, pylônes du pont Alexandre-III, fontaine Stravinsky, Lion de Belfort, fontaines de la Concorde et de Saint-Sulpice.
- Épingles : une aiguille d'encre fine, plantée dans le toit du musée, et une tête en médaillon émaillé (cerclage blanc, champ rouge, pictogramme de musée) qui passe au vert avec une coche quand le musée est fait ; celles des musées hors du trajet du jour s'effacent.
- Toucher un musée ou un monument le cadre en entier sur la carte, et tourne la carte vers sa façade principale quand elle est cachée.
- Une fiche par musée : description, œuvres à voir, adresse, métro, horaires (y compris quand ils changent le week-end).
- Une fiche pour vingt monuments, ouverte en touchant leur nom sur la carte.
- Itinéraire optimisé : un premier plan s'affiche tout de suite, puis une recherche plus poussée tourne en arrière-plan (dans un fil à part quand le navigateur le permet) et le remplace dès qu'elle trouve mieux : d'abord moins de jours, ensuite moins de temps de trajet. Quand le plan atteint le nombre de jours minimal, le site l'indique ; ce minimum est démontré par un calcul simple (la somme des visites, des trajets les plus courts possibles et du déjeuner ne tient pas en moins de jours). Le dernier plan optimisé est gardé sur l'appareil.
- Animations : le fil du parcours se trace en arcs d'un musée à l'autre et une comète le parcourt ; choisir un musée fait naître des ondes au sol, le marquer comme fait ajoute des confettis ; la liste des journées et le trajet du jour s'animent quand ils changent. Tout s'arrête si le système demande de réduire les animations.
- Journées détaillées : chaque musée porte son heure d'arrivée, son attente à l'entrée et son temps de visite ; entre deux musées, le déjeuner, le trajet et, s'il y a lieu, l'attente avant l'ouverture. L'horaire s'additionne ligne à ligne.
- Carte lisible : le cadrage et les noms des étapes évitent les boutons de la carte, les numéros d'étapes ne se chevauchent plus, et la vue 2D est un plan, nord en haut.
- Ma position : le bouton de tri par distance utilise la position du téléphone ; si elle est refusée ou hors de la carte, on touche la maquette là où l'on se trouve.
- Fin de chrono : la carte garde la journée bouclée, le bilan dit l'avance ou le retard sur le plan, et le temps se partage depuis le téléphone (ou se copie).
- Accessibilité : onglets pilotables aux flèches du clavier, annonces lues par les lecteurs d'écran, accueil isolé du reste de la page.

## Lancer le site

Le site est statique : `index.html` et `paris.json` suffisent, sans installation ni compilation.

- En ligne : avec GitHub Pages, branche `main`, dossier racine.
- En local : `python3 -m http.server` dans ce dossier, puis ouvrir `http://localhost:8000` (le fichier `paris.json` est chargé par `fetch`, donc pas d'ouverture directe du fichier).

## Limites à connaître

- Les horaires ont été recoupés en décembre 2026 avec les sites des musées et des offices de tourisme, mais ils changent (jours fériés, travaux, nocturnes) : à revérifier avant de partir. Les durées de visite et les temps de trajet sont des estimations.
- Les hauteurs sont exagérées et les îlots simplifiés ; la proche banlieue est stylisée.
- Musées et monuments partent de leur vrai plan, mais leurs toits, dômes et colonnades sont dessinés de façon évocatrice, sans relevé exact.
- Le musée Fragonard n'est pas nommé dans les données : son bâtiment est celui qui se trouve le plus près de l'adresse. Pour les musées Zadkine et de la Vie romantique, les bâtiments retenus sont ceux de l'enceinte du musée sur OpenStreetMap ; au fond de leur cour, ils se cadrent de plus haut.
- Le drapeau sous l'Arc de triomphe est celui des jours de cérémonie. Le canal Saint-Martin n'est dessiné que là où il est à ciel ouvert : les tronçons couverts, de la Bastille à la rue du Faubourg-du-Temple, ont été retirés à la main.

## Données et crédits

`paris.json` est une base dérivée des sources ci-dessous ; elle est mise à disposition sous licence ODbL, comme OpenStreetMap.

- Immeubles, rues, Seine et parcs : © les contributeurs d'OpenStreetMap (ODbL).
- Hauteurs des bâtiments : IGN, BD TOPO (Licence Ouverte 2.0).
- Voies : Ville de Paris. Communes : IGN, Admin Express.
- Données reprises des projets libres tiny-paris (Wozacosta), rues-de-paris (VadimLimousin), paris-master (ineedisfr-hash) et france-geojson (gregoiredavid).
- Rendu : three.js r128 (licence MIT), chargé depuis un CDN.
- Polices : Bricolage Grotesque et Martian Mono (SIL Open Font License), chargées depuis Google Fonts.

## Réglages communs

Trois touches rapides sur la tour Eiffel, puis un code secret, ouvrent les réglages : durées, horaires, jours de fermeture, musées retenus et un message affiché à tous.
Sur le lien Claude du site, ces réglages sont enregistrés dans la base de l'artefact : tous les visiteurs connectés les voient, et seul le propriétaire peut les modifier.
Ici, sur GitHub, le site lit `reglages.json`.

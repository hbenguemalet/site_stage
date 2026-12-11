# Site stages

Page perso (non indexée) qui liste les stages en design, graphisme, mode, espace, édition et culture
(France et Europe) repérés par un bot, mise à jour toutes les heures par GitHub Actions.

- `index.html`, `style.css`, `theme.css`, `app.js`, `bot.svg` : la page.
- `offres.js` : les offres, réécrites par le bot.
- `bot/` : le bot (pages carrières d'entreprises ; alertes e-mail en option). Réglages : `bot/config.yaml`, `bot/profiles.yaml`.
- `.github/workflows/bot.yml` : lance le bot chaque heure, sauvegarde sa mémoire (branche `bot-data`), publie la page.


## Fonctionnalités de la page
- Tri des offres en 4 listes (à trier, gardées, postulé, écartées), avec annulation.
- Suivi de chaque candidature : relance, entretien, réponse ; mail de relance pré-rempli et rappel agenda (.ics) à J+10.
- Tableau de bord : objectif de candidatures par semaine, entonnoir, historique sur 8 semaines.
- Les offres suivies restent visibles même quand le bot les retire (« Plus en ligne »).
- Glisser au doigt (droite = garder, gauche = écarter), raccourcis clavier (touche `?`), thème sombre.
- Sauvegarde / import des choix (JSON) pour changer d'appareil, export CSV des candidatures.

## Mise en route
1. Settings, Pages, **Source : GitHub Actions**.
2. Onglet Actions, « Bot offres + publication », **Run workflow** (premier lancement).
3. La page est sur `https://hbenguemalet.github.io/site_stage/`.

## Ajouter les alertes e-mail (optionnel)
Crée une boîte dédiée, mets-y des alertes Indeed / HelloWork / LinkedIn, puis ajoute dans Settings, Secrets and variables, Actions :
`IMAP_HOST`, `IMAP_USER`, `IMAP_PASSWORD`, `IMAP_FOLDER`, et passe `sources.email_alerts` à `true` dans `bot/config.yaml`.

Bot d'origine : jobs-bot de Louis Hanquiez, adapté avec son accord.

## Pourquoi ces fonctionnalités
Même moteur que `site-alternance`, réglé pour la recherche de stages (design, graphisme, mode, espace, édition, culture).
- **Bot horaire sur GitHub Actions** : les offres des pages carrières sont collectées sans machine allumée.
- **4 listes, suivi, relance J+10, tableau de bord** : même logique de pipeline de candidature que pour l'alternance.
- **Annonces gardées protégées** (copie IndexedDB, restauration automatique, stockage persistant, code de transfert Safari ↔ app) : sur iPhone, Safari peut vider les données d'un site ; ces garde-fous évitent de perdre la sélection.
- **Bouton « Envoyer ma sauvegarde »** : exporter ses choix via la feuille de partage du téléphone.
- **Onglet Masters** (journalisme culturel, direction artistique ; Lille et Paris) avec fiche, lien officiel, places et filtre alternance : préparer la suite d'études en parallèle des stages.

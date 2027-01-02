# Céline Faro — Hypnothérapeute

Site vitrine statique pour Céline Faro, soignante et hypnothérapeute à Ergué-Gabéric. Le site présente à parts égales les accompagnements des enfants, des adolescents et des adultes. Il précise que Céline exerce toujours en pédiatrie, à l’Hôpital de Quimper, et que son cabinet constitue une activité à mi-temps.

## Fonctionnalités

- Neuf pages responsive pour mobile, tablette et ordinateur
- Navigation avec page active et menu mobile accessible au clavier
- Réservation en ligne via Itiaki avec des boutons harmonisés à la charte du site
- Nom de domaine `hypno29.fr` mis en avant dans les en-têtes, pieds de page et URL canoniques
- Pages dédiées à chaque public, aux techniques, au parcours, aux informations pratiques, aux tarifs et aux mentions légales
- Double rôle de Céline et poursuite de son exercice en pédiatrie, à l’Hôpital de Quimper, avec un cabinet à mi-temps
- Vrai papillon fourni utilisé dans l’accueil et dans le favicon
- Portrait de Céline agrandi dans un médaillon de la page parcours, sans mention hospitalière sous la photo
- Plan d’accès d’origine et photos du cabinet compactes avec agrandissement
- Page « Mentions légales » avec des zones explicitement marquées « À compléter »
- Animations respectant `prefers-reduced-motion`
- Aucun outil de build ni dépendance JavaScript

## Pages

- `index.html` : accueil équilibré entre enfants, ados et adultes
- `enfants.html` : accompagnement des enfants et informations pour les parents
- `ados.html` : hypnose et IMO pour les adolescents
- `adultes.html` : hypnose et IMO pour les adultes
- `techniques.html` : définitions de l’hypnose et de l’IMO, protocole en trois séances
- `parcours.html` : expérience hospitalière toujours active, formations et réseau de cinq professions libérales
- `infos-pratiques.html` : accès par la venelle de la Mairie, plan d’accès d’origine, photos et rendez-vous
- `tarifs.html` : tarifs, règlement et prise en charge
- `mentions-legales.html` : informations légales à compléter avant publication

## Charte graphique

- Prune : `#351827`, `#4A1F38` et `#2B1222`
- Framboise : `#B51763`
- Rose vif : `#E85DAB`
- Rose poudré : `#F3D7E5` et `#FBEEF5`
- Blanc cassé : `#FFF9FC`
- Boutons de réservation : prune au repos et framboise au survol

## Accès au cabinet

Depuis le 1er janvier 2027, l’accès au cabinet se fait par la venelle de la Mairie à Ergué-Gabéric. Adresse postale : 3 place Jean Le Corre, 29500 Ergué-Gabéric.

## Fichiers partagés

- `styles.css` : identité visuelle, composants et mise en page responsive
- `script.js` : menu mobile, animations et année du pied de page
- `assets/` : logo, vrai papillon, favicon, portrait medium, plan d’accès d’origine et photos du cabinet

## Prévisualisation locale

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Ouvrir ensuite `http://127.0.0.1:8000` dans un navigateur.

## Réservation en ligne

Les boutons de réservation ouvrent la page [Itiaki de Céline Faro](https://rdv.itiaki.com/cfaro-hypnotherapie) dans un nouvel onglet sécurisé.

## Avant publication

Les coordonnées téléphoniques et l’adresse e-mail n’ont pas été fournis. Elles restent à ajouter dans la page « Infos pratiques », notamment pour les rendez-vous téléphoniques des enfants de moins de 6 ans.

La page « Mentions légales » contient plusieurs zones « À compléter » : hébergement, contacts, propriété intellectuelle, données personnelles, cookies et conditions d’utilisation. Elles doivent être renseignées et validées avant la mise en ligne.

Le portrait medium et le papillon ont été optimisés et leurs métadonnées ont été retirées. Les photos du cabinet sont chargées en différé et leurs métadonnées EXIF/GPS ont également été retirées. Les polices Fraunces et DM Sans sont chargées depuis Google Fonts, avec des polices système de secours.

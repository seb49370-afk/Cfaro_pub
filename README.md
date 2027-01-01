# Céline Faro — Hypnothérapeute

Site vitrine statique pour Céline Faro, hypnothérapeute à Ergué-Gabéric. La page d’accueil met en avant la spécialisation auprès des enfants et présente également les accompagnements des adolescents et des adultes.

## Fonctionnalités

- Page unique responsive pour mobile, tablette et ordinateur
- Navigation mobile accessible au clavier
- Présentations de l’hypnose ericksonienne et de la thérapie brève IMO
- Parcours professionnel, tarifs et informations pratiques
- Identité graphique harmonisée avec le logo papillon fourni
- Animations respectant `prefers-reduced-motion`
- Aucun outil de build ni dépendance JavaScript

## Charte graphique

- Prune : `#351827`, `#4A1F38` et `#2B1222`
- Framboise : `#B51763`
- Rose vif : `#E85DAB`
- Rose poudré : `#F3D7E5` et `#FBEEF5`
- Blanc cassé : `#FFF9FC`

## Structure

- `index.html` : contenus et structure sémantique
- `styles.css` : identité visuelle et mise en page responsive
- `script.js` : menu mobile, animations et année du pied de page
- `assets/` : logo fourni, papillon détouré et optimisé, favicon SVG

## Prévisualisation locale

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Ouvrir ensuite `http://127.0.0.1:8000` dans un navigateur.

## Avant publication

Les coordonnées téléphoniques, l’adresse e-mail et un éventuel lien de réservation n’ont pas été fournis. Ils restent à ajouter dans la section « Informations pratiques » et dans les appels à l’action avant la mise en ligne.

Les polices Fraunces et DM Sans sont chargées depuis Google Fonts, avec des polices système de secours.

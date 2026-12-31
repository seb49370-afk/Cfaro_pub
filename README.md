# Céline FARO — Site vitrine

Site vitrine one-page en français pour Céline FARO, hypnothérapeute. Le site est statique, responsive et sans dépendance : HTML, CSS et JavaScript natifs.

## Aperçu local

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Ouvrir ensuite `http://127.0.0.1:8000`.

## Personnalisation avant publication

- Remplacer `contact@example.com` dans `script.js` par l’adresse e-mail professionnelle. Le lien de contact et le formulaire utilisent cette constante.
- Remplacer également l’adresse de secours présente dans le lien `data-contact-link` de `index.html` pour les navigateurs sans JavaScript.
- Adapter les textes, les modalités de rendez-vous et les informations pratiques avec Céline FARO.
- Ajouter les mentions légales et la politique de confidentialité obligatoires avant une mise en ligne publique.

Le formulaire ne stocke aucune donnée : il prépare un e-mail dans le logiciel de messagerie du visiteur. Aucun service tiers n’est appelé.

## Structure

- `index.html` : contenu et structure sémantique de la page
- `styles.css` : identité visuelle, mise en page responsive et accessibilité
- `script.js` : menu mobile, animations, FAQ et préparation du message de contact
- `favicon.svg` : icône du site

# La Table d'Émeraude — Sic Mundus Creatus Est

Blog statique de quatre pages, publié par GitHub Pages à `https://elricsonn.github.io/tableemeraude/` (flux `.github/workflows/deploy.yml`, à chaque envoi sur `main`). Pas d'étape de fabrication ni de JavaScript : ce qui est dans le dépôt est ce qui est servi.

| Fichier | Rôle |
|---|---|
| `index.html` | accueil : bandeau, liste des articles, encart du roman |
| `bienvenue.html`, `le-diable-rouge.html` | les deux articles (2018) |
| `a-propos.html` | « À propos » : le sens du nom et le but du site (texte validé par Pascal le 18/12/2026) |
| `ds/` | feuille de style commune à plusieurs sites d'Elricsonn |
| `site.css` | ce qui est propre à ce site |
| `images/` | fond du bandeau, illustrations des articles, couverture du roman |

## Ajouter un article

1. Copier `le-diable-rouge.html` sous un nouveau nom et y remplacer le titre, le texte et l'image.
2. Dans l'en-tête de la nouvelle page, mettre à jour `title`, `description`, `canonical` et les balises `og:` (titre, description, adresse, image).
3. Ajouter sa carte dans la section « Articles » de `index.html`.

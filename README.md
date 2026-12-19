# rucher-des-acacias

Site vitrine du Rucher des Acacias : présentation du miel et des
articles, prix, contact. Adresse prévue : `www.rucher-des-acacias.fr`,
sur GitHub Pages.

- **Niveau de rigueur** : 0 (site statique, aucune donnée).
- **Langues** : code en anglais ; documentation, commits et contenu du
  site en français.

## Structure

- `site/` : le site publié, et rien d'autre.
- `design/` : maquettes, photos originales, étiquettes. Ignoré par git.

## Voir le site en local

Aucune installation ni construction :

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory site
```

Puis ouvrir http://127.0.0.1:8000.

## À faire

- [ ] Design et contenu, à partir des fichiers déposés dans `design/`.
- [ ] Formulaire de contact : choisir le service qui reçoit les messages
      (GitHub Pages n'exécute rien côté serveur).
- [ ] Mentions légales et information sur les données du formulaire.
- [ ] Dépôt GitHub, publication de `site/` par GitHub Actions, domaine et
      HTTPS. Retirer alors `noindex` de `site/index.html`.

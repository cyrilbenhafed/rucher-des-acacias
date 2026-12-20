# rucher-des-acacias

Site vitrine du Rucher des Acacias : présentation du miel et des
articles, prix, contact. Adresse prévue : `www.rucher-des-acacias.fr`,
sur GitHub Pages.

- **Niveau de rigueur** : 0 (site statique, aucune donnée).
- **Langues** : code en anglais ; documentation, commits et contenu du
  site en français.

## Structure

- `site/` : le site publié, et rien d'autre. Trois pages, `index.html`
  (accueil), `commander.html` (contact) et `mentions-legales.html`, avec
  une feuille de style commune. Navigation et pied de page sont recopiés
  dans chacune : les modifier ensemble.
- `design/` : maquettes, photos originales, étiquettes. Ignoré par git.

## Design

Tout part de l'étiquette du pot (`design/design.jpg`), entièrement
dessinée par l'apiculteur, qui en détient les droits : les dessins de
`site/images/` en sont la version vectorisée, la texture kraft un
échantillon, et les couleurs en haut de `site/styles.css` un relevé.
Titres en Italiana, texte en Lato (réduit aux caractères latins et
renommé « Rucher Text », comme sa licence l'exige). Les licences sont
dans `site/fonts/`.

## Commande

La page `commander.html` annonce des commandes « à venir ». Le
formulaire prévu est prêt dans le commit « Site : accueil, commande et
mentions légales » : il ouvre la messagerie du visiteur avec le texte
prérempli (`mailto:`), car aucun service tiers ne doit recevoir les
messages. Livraison uniquement.

## Publication

Un push sur `main` publie `site/` sur GitHub Pages
(`.github/workflows/pages.yml`).

## Voir le site en local

Aucune installation ni construction :

```bash
python3 -m http.server 8490 --bind 127.0.0.1 --directory site
```

Puis ouvrir http://127.0.0.1:8490. Pour voir le site depuis un autre
appareil du réseau Tailscale, remplacer `127.0.0.1` par l'adresse que
donne `tailscale ip -4`.

## À faire

- [ ] Contenu à compléter : autres articles, photos.
- [ ] Activer `contact@rucher-des-acacias.fr` avant la mise en ligne :
      l'adresse figure dans les mentions légales.
- [ ] Ouvrir les commandes : remettre le formulaire, une fois
      `contact@` testée.
- [ ] Téléphone : à ajouter sur `commander.html` et
      `mentions-legales.html` quand le numéro sera connu.
- L'adresse postale n'est pas publiée, par choix : seule la commune
  figure sur le site. Ne pas l'ajouter dans le dépôt, qui est public.
- [ ] Mentions légales à compléter : médiateur de la consommation et
      téléphone de l'hébergeur.
- [ ] Dépôt GitHub, Pages réglé sur « GitHub Actions », domaine et HTTPS.
      À l'ouverture au public, retirer `noindex` de des trois pages.

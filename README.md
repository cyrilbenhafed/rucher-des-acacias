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

Le formulaire de `commander.html` ouvre la messagerie du visiteur avec
le texte prérempli (`mailto:`). Choix délibéré : aucun service tiers ne
reçoit les messages, et le site ne collecte aucune donnée.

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
- [ ] Créer la boîte `contact@rucher-des-acacias.fr` avant la mise en
      ligne : les commandes y arrivent.
- [ ] Téléphone : à ajouter sur `commander.html` et
      `mentions-legales.html` quand le numéro sera connu.
- [ ] Mentions légales à compléter : médiateur de la consommation et
      téléphone de l'hébergeur.
- [ ] Dépôt GitHub, publication de `site/` par GitHub Actions, domaine et
      HTTPS. Retirer alors `noindex` de `index.html` et de
      `commander.html`, mais le garder sur `mentions-legales.html` :
      l'adresse ne doit figurer que là, sans être mise en avant.

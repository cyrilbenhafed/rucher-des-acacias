# rucher-des-acacias

Site vitrine du Rucher des Acacias : présentation du miel et des
articles, prix, contact. Adresse prévue : `www.rucher-des-acacias.fr`,
sur GitHub Pages.

- **Niveau de rigueur** : 0 (site statique, aucune donnée).
- **Langues** : code en anglais ; documentation, commits et contenu du
  site en français.

## Structure

- `site/` : le site publié, et rien d'autre. Quatre pages, `index.html`
  (accueil), `commander.html` (contact), `bon-de-commande.html`
  (commande groupée) et `mentions-legales.html`, avec une feuille de
  style commune. Navigation et pied de page sont recopiés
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
le texte prérempli (`mailto:`) : le site ne reçoit ni ne stocke aucun
message. `contact@rucher-des-acacias.fr` est un alias qui transfère à
l'apiculteur ; il répond au message transféré, jamais
directement, pour que son adresse reste cachée. Livraison uniquement.

### Commande groupée

`bon-de-commande.html` sert à la fois de feuille à imprimer (A4,
20 lignes) et de formulaire qui calcule les montants. La saisie reste
dans le navigateur : rien n'est envoyé ni enregistré. La page est liée
depuis `commander.html` et porte `noindex` tant que l'accueil ne
présente ni le miel de châtaignier ni le pot de 1 kg.

`bon-de-commande.pdf` est l'impression de la page vierge. Après un
changement de prix ou de mise en page, le refaire : ouvrir la page,
« Imprimer ma saisie » sans rien saisir, enregistrer en PDF sans
en-têtes ni pieds de page. Les prix sont dans l'en-tête du tableau, en
double : le texte affiché et `data-price`, qui sert au calcul.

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

- [ ] Présenter le miel de châtaignier et le pot de 1 kg sur le site, puis
      retirer `noindex` de `bon-de-commande.html`.
- [ ] Contenu à compléter : autres articles, photos.
- [ ] Téléphone : à ajouter sur `commander.html` et
      `mentions-legales.html` quand le numéro sera connu.
- L'adresse postale n'est pas publiée, par choix : seule la commune
  figure sur le site. Ne pas l'ajouter dans le dépôt, qui est public.
- [ ] Mentions légales à compléter : médiateur de la consommation et
      téléphone de l'hébergeur.
- [ ] Cocher « Enforce HTTPS » dans GitHub Pages dès que le certificat est
      créé.

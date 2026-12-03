# Tenues de jeu LNR · V0.3.5

Site de dépôt, de validation et de compatibilité des tenues de jeu (TOP 14 et PRO D2).
Cette version contient **l'admin** (suivi, validation, paires à trancher, matrices, catalogue, visuels)
et **l'espace club** : un lien secret par club, pour déposer ses tenues et suivre leur état.
La V0.3.0 ajoute l'**export** PDF ou PowerPoint des matrices (onglet Export) et l'affichage en **orange**
des paires encore à trancher.
Les options par déplacement, publiées depuis l'admin, arrivent dans la version suivante.

## V0.3.5

- Onglet Tenues : toutes les tenues de chaque club, dans l'ordre choisi, y compris celles ajoutées sur la plateforme.
  Une tenue hors matrices est affichée en pointillés avec la raison (BAT non reçu, design à corriger, visuels à découper).
- Une tenue ajoutée sur la plateforme entre dans les matrices et les exports dès qu'elle a des visuels découpés ou des
  couleurs, sans attendre la validation du design (elle est signalée « Design pas encore validé »), sauf si son design est à corriger.
- Si seul le maillot est découpé, le short et les chaussettes sont dessinés avec les couleurs relevées sur le maillot.
- Le navigateur revérifie les fichiers du site à chaque visite (en-tête Cache-Control) : une nouvelle version s'affiche sans vider le cache.
Rien à faire dans Supabase.

## V0.3.4

- Visuels découpés sur le BAT : dans le dossier d'une tenue, tracez un cadre autour du maillot, du short et des chaussettes
  sur le BAT. Le fond est retiré, le visuel remplace celui du catalogue ou le gabarit recoloré, et les couleurs du maillot
  sont relevées sur ce visuel pour le calcul de compatibilité. Les visuels sont enregistrés dans la fiche de la tenue.
- Noms et ordre des tenues : bouton « Noms et ordre » sur chaque club (onglet Suivi). L'ordre est repris dans les matrices,
  les exports et l'espace club.
- Tenue complète (maillot, short, chaussettes) dans les matrices, la liste « À trancher », la fiche d'une paire et les
  exports PDF et PowerPoint, avec des visuels agrandis.
Rien à faire dans Supabase.

## V0.3.3

Admin : le compte connecté s'affiche à côté de « Se déconnecter », en rouge s'il n'est pas autorisé à enregistrer.
Une session expirée (PC en veille, onglet ouvert longtemps) est renouvelée automatiquement avant de réessayer
l'enregistrement. Le message d'erreur distingue désormais compte non autorisé et session expirée.
Rien à faire dans Supabase.

## V0.3.2

Fiche d'une paire : la jauge de proximité retrouve sa zone orange d'incertitude autour du seuil, et le texte indique
« à vérifier » quand le calcul tombe dans cette zone.

## V0.3.1

Habillage aux couleurs de la LNR (bleu marine et rouge du logo) : page d'accueil, bandeau de l'admin et de l'espace club,
couverture et en-têtes des exports PDF et PowerPoint. Le logo est dans `public/img/lnr-logo.png` (et `lnr-logo-hd.png`
pour les exports). Décompressez et envoyez sur GitHub, rien à faire dans Supabase.

## Passer de la V0.2.0 à la V0.3.0

Décompressez le zip à la racine du dépôt et envoyez sur GitHub. Rien à faire dans Supabase.

## Passer de la V0.1.0 à la V0.2.0

1. Décompressez le zip à la racine du dépôt (il ne contient pas `public/config.js`, vos réglages sont conservés).
2. Dans Supabase, *SQL Editor* : collez et lancez `supabase/V0.2.0-espace-club.sql`. Rien à y modifier.
3. Envoyez sur GitHub : le site se redéploie.
4. Dans l'admin, onglet Suivi : « Lien club » sur un club, ou « Copier les liens des clubs » pour tout un championnat.

Site statique : aucune installation, aucune commande de construction.

## Ce que contient le dossier

Seul le dossier `public/` est mis en ligne. Le reste sert à l'installation et reste dans le dépôt.

| Fichier | Rôle |
|---|---|
| `public/index.html` | Page d'accueil, sans contenu sensible |
| `public/admin.html` | L'application LNR |
| `public/club.html` | L'espace club, ouvert avec le lien personnel du club |
| `public/commun.js` | Code partagé, dont les règles du cahier des charges (emplacements, plafonds) |
| `public/config.js` | Les deux réglages Supabase à renseigner |
| `public/data.json`, `public/img/` | Catalogue 2026-2027 : clubs, tenues, calendrier, verdicts du document |
| `public/gabarits/` | Gabarits recolorés pour les visuels |
| `public/lib/` | Bibliothèques : lecture PDF, client Supabase, création de PDF et de PowerPoint |
| `public/_headers`, `public/robots.txt` | Demandent aux moteurs de recherche de ne pas indexer le site |
| `supabase/schema.sql` | Script complet de la base, pour une installation neuve (non publié) |
| `supabase/V0.2.0-espace-club.sql` | Ajout de l'espace club à une base V0.1.0 |
| `wrangler.jsonc` | Indique à Cloudflare que le site est le dossier `public/` |
| `.github/workflows/keepalive.yml` | Empêche la mise en pause du projet Supabase gratuit |

## Tester avant toute configuration

Tant que `public/config.js` est vide, `admin.html` s'ouvre en **mode démonstration** : pas de mot de passe,
les saisies restent dans le navigateur, les images de BAT ne sont pas conservées.
Pour l'ouvrir en local, lancez à la racine `python -m http.server 8000 --directory public` puis allez sur
`http://localhost:8000/admin.html` (un double-clic sur le fichier ne suffit pas).

## Mise en service

### 1. Supabase

1. Créez un projet, **région européenne** (Paris ou Francfort).
2. *Authentication > Users > Add user* : créez le compte LNR (adresse + mot de passe), en cochant la
   confirmation automatique. L'adresse sert d'identifiant de connexion.
3. *Authentication*, réglages du fournisseur Email : **désactivez les inscriptions** de nouveaux utilisateurs.
4. Ouvrez `supabase/schema.sql`, remplacez `REMPLACER@exemple.fr` (dernière ligne) par l'adresse du compte LNR,
   puis collez tout le fichier dans *SQL Editor* et lancez-le.
5. *Project Settings > API* : copiez l'URL du projet et la clé publique (« anon » ou « publishable »)
   dans `public/config.js`.

### 2. GitHub

Déposez le contenu du dossier dans un dépôt **privé**, puis ajoutez deux secrets
(*Settings > Secrets and variables > Actions*) : `SUPABASE_URL` et `SUPABASE_ANON_KEY`, avec les mêmes
valeurs que dans `public/config.js`. Ils servent uniquement à la tâche hebdomadaire.

### 3. Cloudflare

*Workers & Pages > Create*, reliez le dépôt GitHub. Commande de construction vide, commande de déploiement
`npx wrangler deploy` : le fichier `wrangler.jsonc` indique que le site est le dossier `public/`.
(Avec l'ancien écran « Pages » : aucun préréglage, commande vide, dossier de sortie `public`.)
Chaque envoi sur GitHub redéploie le site.

## Ce qui protège quoi

- La base n'accepte que le compte dont l'adresse figure dans la table `admins`. Un autre compte, même créé,
  ne lit et ne modifie rien.
- Les images de BAT sont dans un espace de stockage privé, lisible seulement par ce compte.
- Un club n'accède à la base que par son lien : il voit ses propres tenues (sans l'historique interne ni les
  images), et peut déposer pour lui seul. Tout ce qu'il envoie est revérifié par la base. Quiconque détient le
  lien peut déposer au nom du club ; « Régénérer le lien » rend l'ancien inutilisable.
- Les commentaires saisis lors d'une validation ou d'une demande de correction sont visibles par le club.
- Le catalogue 2026-2027 (`public/data.json`, `public/img/`) fait partie des fichiers du site : il est accessible à qui
  connaît l'adresse exacte d'un fichier. Ces tenues sont déjà portées cette saison. Celles de la saison
  suivante passeront par la base, pas par ces fichiers.

## Limites connues de cette version

- Un seul compte partagé : l'historique indique le prénom saisi en haut de page, sans le vérifier.
- Pas de mise à jour en direct : les données se rechargent à l'ouverture, au retour sur l'onglet, ou avec « Actualiser ».
- Un PDF de plusieurs pages : seule la première est enregistrée (une page par tenue).
- L'espace club n'a pas pu être essayé sur le vrai projet Supabase avant livraison : son script a été exécuté
  sur un PostgreSQL local et la page testée contre une base simulée. Le dépôt d'image par un club est le point
  à vérifier en premier.
- Un nouveau dépôt du club remet à zéro la validation du design et des partenaires de la tenue concernée.

## Mises à jour

Les zips sont livrés sans `public/config.js`, pour ne pas écraser vos réglages.
`supabase/schema.sql` est remplacé à chaque version : l'adresse du compte LNR y revient à sa valeur d'exemple,
sans conséquence tant que vous ne relancez pas ce script.

## Couleurs des matrices

- **Vert / rouge** : verdict du document 2026-2027, du calcul (paire absente du document), ou décision prise dans l'admin.
- **Orange** : paire à trancher (le document hésite, se contredit, ou s'écarte nettement du calcul ; ou nouvelle tenue
  proche du seuil). Le symbole indique l'avis du document, ou du calcul à défaut. Une décision fait passer la case
  au vert ou au rouge, dans les deux sens du déplacement.

## Export

Onglet Export : choix des clubs (visiteurs) et des journées, page de couverture facultative, 8 déplacements par page,
soit une ou deux pages par club pour une saison entière. Les cases orange sortent en orange avec un « ? ».
Le PowerPoint est modifiable ; une saison complète de PRO D2 pèse environ 8 Mo.

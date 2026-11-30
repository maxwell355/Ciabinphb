# Invitations gala AB-INPHB

Application web statique (un seul fichier `index.html`, sans base de données, sans build).

## Contenu du dossier
- `index.html` : toute l'application (logo, fond et image du budget sont intégrés)
- `vercel.json` : réglages Vercel (en-têtes, URL propres)
- `.gitignore` : fichiers à ne pas envoyer sur GitHub

## Option A : via GitHub (recommandé, mises à jour faciles)
1. Créez un compte gratuit sur https://github.com puis un dépôt (bouton « New »), par exemple `gala-ab-inphb`.
2. Cliquez « uploading an existing file » et déposez les fichiers du dossier (`index.html`, `vercel.json`, `.gitignore`), puis « Commit changes ».
3. Allez sur https://vercel.com, connectez-vous avec GitHub, puis « Add New… » → « Project ».
4. Choisissez le dépôt `gala-ab-inphb` → « Import ».
5. Ne changez aucun réglage (Framework Preset : « Other », pas de commande de build, pas de dossier de sortie) → « Deploy ».
6. Au bout d'environ 30 secondes, Vercel affiche votre lien public : `https://gala-ab-inphb.vercel.app` (ou similaire).

## Option B : via la ligne de commande (sans GitHub)
Il faut Node.js installé (https://nodejs.org).
```bash
cd gala-ab-inphb
npx vercel          # première fois : connexion, puis répondre aux questions par Entrée
npx vercel --prod   # publie la version finale et donne le lien public
```

## Choisir un joli nom de lien
Vercel → votre projet → Settings → Domains → ajoutez par exemple `gala-ab-inphb.vercel.app` (si le nom est libre).

## Mettre à jour l'application
- Option A : remplacez `index.html` sur GitHub puis « Commit » : Vercel republie automatiquement.
- Option B : relancez `npx vercel --prod`.

## À vérifier après la mise en ligne (sur un iPhone ET un Android)
1. Saisie d'un nom → la carte s'affiche avec ce nom.
2. Un nom très long reste dans le cadre.
3. « Télécharger ma carte » (PNG) et « JPG » donnent une image complète.
4. « Ajouter au calendrier », « Google Agenda », « Itinéraire » s'ouvrent.
5. « Je confirme ma présence » ouvre WhatsApp avec le message prérempli.
6. « Voir le budget » et « Infos pratiques » s'affichent.

## Remarques
- Le lien doit être en `https://` (Vercel le fournit) pour que téléchargement et presse-papiers fonctionnent.
- Les polices (Google Fonts) et la météo (Open-Meteo) demandent une connexion Internet. Sans elles, l'application reste utilisable avec des polices de secours.
- Les confirmations de présence arrivent par WhatsApp au +225 05 56 97 15 66. Pour changer de numéro, remplacez `2250556971566` dans `index.html`.
- Aucune donnée n'est enregistrée sur un serveur : le nom saisi reste uniquement sur l'appareil de l'invité.
- Le plan gratuit « Hobby » de Vercel suffit pour ce projet.

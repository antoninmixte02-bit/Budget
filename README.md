# Budget — Application de gestion de budget personnel

## Guide d'installation pas à pas

Ce projet est une application web qui peut être installée sur votre iPad comme une application native, avec icône sur l'écran d'accueil et fonctionnement hors ligne.

### Étape 1 — Créer un compte GitHub

Rendez-vous sur https://github.com et créez un compte gratuit si vous n'en avez pas déjà un.

### Étape 2 — Créer un nouveau dépôt

Une fois connecté, cliquez sur le bouton "+" en haut à droite, puis "New repository". Donnez-lui un nom (par exemple `budget-app`), laissez-le en public, et cliquez sur "Create repository".

### Étape 3 — Téléverser les fichiers du projet

Sur la page de votre nouveau dépôt vide, cliquez sur "uploading an existing file". Glissez-déposez tous les fichiers et dossiers de ce projet (ou compressez-les en ZIP et glissez le ZIP, GitHub le décompressera). Cliquez ensuite sur "Commit changes" en bas de la page.

Vous devez voir apparaître la structure suivante : `package.json`, `index.html`, `vite.config.js`, le dossier `src/`, le dossier `public/`, etc.

### Étape 4 — Déployer sur Vercel

Rendez-vous sur https://vercel.com et créez un compte gratuit en vous connectant avec votre compte GitHub. Cliquez ensuite sur "Add New..." puis "Project". Sélectionnez le dépôt `budget-app` que vous venez de créer.

Vercel détectera automatiquement qu'il s'agit d'un projet Vite. Laissez tous les paramètres par défaut et cliquez sur "Deploy". Le déploiement prend environ une minute.

Une fois terminé, Vercel vous fournit une URL du type `https://budget-app-xxxxx.vercel.app`. Cette URL est votre application en ligne.

### Étape 5 — Installer sur votre iPad

Ouvrez Safari sur votre iPad (cela ne fonctionne pas avec Chrome sur iOS pour cette étape précise) et accédez à l'URL Vercel. Touchez le bouton de partage (carré avec une flèche vers le haut) en haut de l'écran, puis faites défiler les options et choisissez "Sur l'écran d'accueil". Confirmez le nom "Budget" et touchez "Ajouter".

L'icône apparaît maintenant sur votre écran d'accueil. Lorsque vous la touchez, l'application s'ouvre en plein écran sans la barre Safari, exactement comme une application native.

### Mises à jour ultérieures

Pour modifier l'application, il vous suffit de mettre à jour les fichiers sur GitHub. Vercel redéploie automatiquement à chaque modification, et la nouvelle version est disponible immédiatement sur votre iPad lors de la prochaine ouverture.

## Notes techniques

Les données sont stockées localement sur votre iPad via le `localStorage` du navigateur. Cela signifie qu'elles restent privées sur votre appareil et ne sont jamais envoyées sur internet. En contrepartie, si vous changez d'iPad ou supprimez les données du site dans les réglages Safari, les saisies seront perdues. Pensez à noter occasionnellement vos chiffres importants ailleurs si nécessaire.

L'application fonctionne entièrement hors ligne une fois chargée pour la première fois.

## Structure du projet

Le code source du composant principal se trouve dans `src/BudgetApp.jsx`. Si vous souhaitez modifier l'interface ou les calculs, c'est dans ce fichier que tout se passe.

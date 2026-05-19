# Circuits voiture

Application HTML statique prête pour Vercel.

## Déploiement GitHub + Vercel

1. Créer un dépôt GitHub.
2. Ajouter ces fichiers à la racine du dépôt.
3. Importer le dépôt dans Vercel.
4. Framework preset : Other.
5. Build command : vide.
6. Output directory : `.`.
7. Deploy.

## Déploiement CLI

```bash
npm i -g vercel
vercel login
vercel
vercel --prod
```

## Notes

- L'application est statique.
- Les fichiers Excel restent locaux chez l'utilisateur.
- L'enregistrement direct dans le fichier Excel fonctionne seulement dans les navigateurs compatibles avec la File System Access API, comme Chrome ou Edge, et sur HTTPS ou localhost. Sinon, l'application propose un téléchargement de secours.

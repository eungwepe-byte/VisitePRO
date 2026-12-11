# VisitePRO

Plateforme web en français pour préparer les visites de chantier, suivre les contrôles et éditer un rapport.

## Utilisation

Ouvrir [`index.html`](index.html) dans un navigateur moderne, ou accéder au site publié avec GitHub Pages. L’application est statique et ne nécessite ni serveur ni installation. Les données de projet sont conservées dans le stockage local du navigateur ; elles ne sont pas synchronisées entre appareils. Utilisez l’export JSON pour sauvegarder ou transférer une visite. Le rapport peut être imprimé ou enregistré en PDF depuis la fenêtre d’impression.

## Publication GitHub Pages

Le workflow `.github/workflows/pages.yml` déploie automatiquement le site à chaque mise à jour de `main`. Dans **Settings → Pages**, choisir **GitHub Actions** comme source si GitHub Pages n’est pas encore activé pour ce dépôt.

## Données

Les visites restent dans le navigateur utilisé. N’inscrivez pas d’informations sensibles et exportez régulièrement vos données. Le contenu de la base de points est un support de visite et ne remplace pas les plans, normes, pièces contractuelles ni l’avis d’un professionnel compétent.

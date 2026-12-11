Ajout des icônes d'installation — VisitePRO

Fichiers à déposer à la RACINE du dépôt (et non dans un sous-dossier) :
  icon-192.png            icône 192 × 192 (exigée par Chrome pour l'installation)
  icon-512.png            icône 512 × 512
  icon-maskable-512.png   variante « maskable » (recadrage d'écran d'accueil)
  apple-touch-icon.png    180 × 180 (écran d'accueil iOS)
  favicon-32.png          favicon de secours
  manifest.webmanifest    manifeste mis à jour : ses icônes pointent désormais
                          vers ./icon-192.png, ./icon-512.png, ./icon-maskable-512.png

Procédure GitHub
  1. github.com/eungwepe-byte/VisitePRO → Add file → Upload files
  2. glisser les six fichiers ci-dessus (ils se placent à la racine)
  3. Commit changes → le workflow Pages redéploie automatiquement

Vérification attendue (dès le site en ligne) :
  https://eungwepe-byte.github.io/VisitePRO/icon-192.png  → 200
  https://eungwepe-byte.github.io/VisitePRO/manifest.webmanifest → 200
  puis : Chrome sur Android → menu ⋮ → « Installer » ; iPhone → Partager → « Ajouter à l'écran d'accueil ».

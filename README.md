# Training — version 1.0

Application personnelle de musculation, installable sur iPhone comme application web (PWA). Aucun compte ni serveur de données. Le code est statique ; les entraînements restent dans IndexedDB sur l'appareil.

## Installation sur iPhone (depuis un PC Windows ou un Mac)

1. Décompresser `Training-v1.zip`. Le dossier obtenu contient `index.html`, `styles.css`, `app.js`, `core.js`, `manifest.webmanifest`, `sw.js` et `icons/`. Conserver cette structure.
2. Ouvrir https://github.com/ et créer un compte gratuit si nécessaire.
3. Créer un dépôt via https://github.com/new, nom `training`, visibilité **Public** (pour GitHub Pages gratuit), cocher « Add a README file » si proposé, puis « Create repository ». Le code et le site seront publics ; ne jamais y déposer un bilan, une sauvegarde JSON ou des informations personnelles. Seul un programme d'exemple est fourni dans le code.
4. Dans le dépôt, cliquer sur **Add file > Upload files**. Glisser les fichiers extraits et le dossier `icons` dans la zone de dépôt (pas l'archive ZIP ni le dossier parent). Vérifier que `index.html` est à la racine et que `icons/` contient les trois images. Les autres fichiers, README et tests inclus, sont facultatifs pour le fonctionnement. Valider avec **Commit changes**. Le fichier caché `.nojekyll` peut être créé via Add file > Create new file si son transfert n'est pas possible ; il désactive le traitement Jekyll.
5. Ouvrir **Settings > Pages > Build and deployment**. Dans Source, choisir **Deploy from a branch**, puis `main` et `/(root)`, puis Save.
6. Après publication, la section Pages indique l'adresse réelle du site, normalement `https://TON-IDENTIFIANT.github.io/training/`. Cliquer sur le lien pour vérifier que l'accueil s'affiche. Cette adresse est un exemple, pas un site déjà publié.
7. Ouvrir cette adresse dans Safari sur l'iPhone. Dans le menu Partager (ou menu de Safari selon la version), choisir **Sur l'écran d'accueil**, activer **Ouvrir comme app web** si proposé, puis Ajouter. L'icône Training apparaît.
8. Lancer l'application depuis cette icône avec Internet au premier lancement. Laisser la mise en cache se terminer. Puis fermer et rouvrir Training en mode avion : vérifier l'accueil, un import, un chrono et le stockage. Si cela échoue, repasser en ligne et vérifier la publication de tous les fichiers.
9. Dans Réglages, tester les sons, activer le maintien d'écran. Tester les bips avec et sans AirPods avant une vraie séance.

Documentation officielle :
- Apple : https://support.apple.com/guide/iphone/open-as-web-app-iphea86e5236/ios
- GitHub : https://docs.github.com/fr/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Utilisation quotidienne

1. Nouvelle séance > coller le tableau fourni par le coach (utiliser le menu de collage de l'iPhone si le bouton Coller ne fonctionne pas).
2. Analyser le tableau, vérifier le titre et les valeurs, corriger les éventuels avertissements, puis Commencer la séance.
3. Modifier la charge et les répétitions réellement effectuées. Valider la série ; le repos démarre automatiquement. Pour un exercice unilatéral, terminer les deux côtés. Pour un effort chronométré, démarrer manuellement.
4. En fin de séance, compléter les sensations si souhaité. Copier le bilan pour le coach, puis enregistrer la séance dans l'historique.
5. Dans Réglages, exporter régulièrement la sauvegarde JSON vers Fichiers/iCloud Drive. L'export CSV est destiné à la consultation dans un tableur.

### Tableau recommandé

```markdown
Nom de la séance : Haut du corps
| Exercice | Charge | Séries × reps | Repos | Consignes |
|---|---|---|---|---|
| Développé couché haltères | 2 × 16 kg | 3 × 10 | 90 s | Garder 2 reps en réserve |
| Rowing unilatéral | 25 kg | 3 × 10/côté | 90 s | Sans rotation |
| Tractions | Poids du corps | 3 × 5 | 120 s | Mouvement propre |
| Gainage | Poids du corps | 3 × 45 s | 60 s | Respirer |
```

Une charge `60 puis 90 kg` doit correspondre à deux séries ; `2 × 27,5 kg` représente deux haltères. Pour les charges différentes par côté, privilégier `Droit 20 kg / Gauche 22 kg`. Pour les formats non reconnus (ex. superséries, dégressives complexes à l'intérieur d'une série), séparer les étapes en lignes et vérifier manuellement les données. Les séries dégressives d'une ligne avec charges successives sont prises en charge quand une charge correspond à chaque série. Un repos `—` ou `0 s` signifie aucun repos. Les champs absents ne sont pas inventés. Le titre peut être renseigné lors de la vérification.

## Mise à jour

Exporter d'abord un JSON. Remplacer les fichiers du même dépôt, à la même adresse HTTPS et dans la même structure. Incrémenter le nom du cache dans `sw.js` (et la version affichée dans app.js) pour chaque nouvelle version. Le service worker attend avant activation ; Training propose une mise à jour à l'accueil si aucune séance n'est en cours. Les données IndexedDB sont indépendantes du cache. Éviter de changer de domaine ou de chemin d'installation, et ne jamais supprimer les données Safari sans sauvegarde. Tester une mise à jour sur un appareil de test avant d'utiliser une nouvelle version au quotidien.

## Limites importantes

- L'archive est prête à publier, mais aucun site public n'a été déployé. L'installation nécessite le premier hébergement HTTPS par l'utilisateur.
- Les bips sont synthétisés avec Web Audio, sans fichiers externes. Le signal sonore est prévu à 10 s, 3/2/1 s, début/fin du repos, fin d'effort et fin de séance/exercice. Les restrictions d'iOS (silencieux, audio Bluetooth, écran verrouillé, suspension) peuvent empêcher leur émission. Le maintien de l'écran dépend de Screen Wake Lock API. Pas de garantie sonore en arrière-plan.
- Les chronomètres sont calculés à partir d'échéances absolues. Après suspension, l'état est recalculé au retour. Un effort n'est jamais démarré automatiquement.
- IndexedDB n'est pas une sauvegarde permanente. L'espace peut être évincé par le système. Exporter le JSON régulièrement. Une restauration remplace les données après confirmation.
- Le parseur reconnaît les formats documentés, pas tous les tableaux arbitraires. Vérifier toujours l'aperçu. Les graphiques regroupent les exercices par nom exact normalisé ; donner un nom distinct aux machines ou configurations différentes. Les graphiques ne comparent pas les types de charge hétérogènes.
- Les données sont sauvegardées après les séries et modifications importantes. Les modifications de brouillon avant le démarrage ne sont pas conservées lors d'une fermeture. Une séance terminée doit être enregistrée depuis l'écran de bilan (elle reste récupérable auparavant).
- Pas de synchronisation automatique entre appareils. Les exports sont locaux et ne sont envoyés à aucun serveur.

## Développement et tests

Fichiers : index.html (entrée), styles.css (interface), core.js (parseur et moteur), app.js (UI, IndexedDB, audio, export), sw.js (cache), manifest.webmanifest (installation), icons/ (icônes). Aucune dépendance externe ni compilation requise. Lancer `npm test` avec Node.js 18+ pour les tests du moteur ; pour un essai local, `python -m http.server 8000` et ouvrir `http://localhost:8000` (la PWA exige HTTPS hors localhost).

Résultats au 2 décembre 2026 : 10 tests unitaires réussis (import réel, charges, durées, champs absents, chronométrage, unilatéral, bilan et fin de séance) ; syntaxe JavaScript vérifiée. Le test Chromium de bout en bout n'a pas pu démarrer : navigation vers le serveur local bloquée par la politique de l'environnement. Les tests de l'interface, IndexedDB, service worker, installation réelle, audio, AirPods et Wake Lock sur iPhone restent à réaliser. Cette version est une première version à valider sur ton appareil, pas une application certifiée.

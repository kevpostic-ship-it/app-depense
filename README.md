# Clair — suivi des dépenses

Application de budget personnel en français, pensée pour le mobile et installable comme une PWA.

## Démarrer

Ouvrez `index.html` dans un navigateur. Pour utiliser l’installation sur l’écran d’accueil et le mode hors connexion, servez le dossier en HTTPS ou sur `localhost` (par exemple avec `python -m http.server 8000`), puis ouvrez l’adresse locale sur votre téléphone.

## Fonctions

- Tableau de bord mensuel avec dépenses, budget restant, rythme quotidien et évolution.
- Ajout de dépenses avec montant, catégorie, date et note facultative.
- Historique du mois et vue étendue des transactions.
- Historique complet avec recherche et filtre par catégorie.
- Enveloppes mensuelles ajustables, au total comme par catégorie.
- Salaire net mensuel avec estimation du montant restant après les dépenses enregistrées.
- Dépenses récurrentes mensuelles générées dans le suivi.
- Export CSV de l'historique pour l'ouvrir dans un tableur.
- Numérisation des tickets par caméra ou image, avec lecture automatique du texte et préremplissage à vérifier.
- Budgets indicatifs par catégorie et conseils de réduction des dépenses.
- Données conservées localement dans le navigateur, sans compte ni serveur.
- Cache hors connexion pour l’application installée.

Le budget total (2 200 €) et les enveloppes par catégorie sont des valeurs de départ que vous pouvez modifier dans l'application.

La lecture OCR télécharge Tesseract.js et le modèle français lors du premier scan; elle nécessite une connexion internet. La prise de photo par caméra et l’installation PWA nécessitent HTTPS ou `localhost`. L’image n’est pas envoyée à un serveur de l’application.

## Mise en ligne gratuite

Le site est préparé pour GitHub Pages. Suivez [DEPLOY.md](DEPLOY.md) pour activer gratuitement la publication depuis la branche `main`.

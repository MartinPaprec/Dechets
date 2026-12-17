# Académie Déchets : QCM interactif

Site statique gratuit pour GitHub Pages, construit à partir de l'onglet **QCM** du classeur « Encyclopédie QCM Gestion des déchets France - niveau intermédiaire.xlsx ». Toutes les questions sont de niveau intermédiaire.

## Mise en ligne

1. Créez un dépôt GitHub, par exemple `academie-dechets`, de préférence **public** pour utiliser GitHub Pages gratuitement.
2. Déposez **à la racine** les quatre fichiers `index.html`, `style.css`, `app.js` et `questions.json` (bouton **Add file > Upload files**), puis validez avec **Commit changes**.
3. Dans **Settings > Pages**, choisissez **Deploy from a branch**, branche **main**, dossier **/(root)**, puis **Save**.
4. Ouvrez l'adresse indiquée par GitHub Pages une fois le déploiement terminé, généralement `https://VOTRE-PSEUDO.github.io/academie-dechets/`.

Ne pas ouvrir `index.html` directement depuis le disque : le chargement de `questions.json` exige un serveur web.

## Fonctionnement

- Tirage aléatoire sans doublon dans un questionnaire, par domaine et niveau.
- Par défaut, seules les questions marquées **Vérifiée** sont proposées : **942** sur **1 000**. Cochez l'option pour inclure les **58** questions **À vérifier**.
- Les questions sans réponse sont comptées comme incorrectes.
- **Dès qu’une réponse est sélectionnée**, la bonne réponse et son explication apparaissent immédiatement. La réponse est verrouillée et le bouton Suivante devient disponible.
- À la fin : score global, score par domaine, correction et explications.
- Onglet **Mes résultats** : cumul par domaine et historique des sessions, avec export JSON.
- Les scores sont enregistrés en `localStorage` : **ils restent dans le même navigateur sur le même appareil**. Ils ne sont **pas synchronisés** entre ordinateurs et peuvent disparaître si les données du navigateur sont effacées.
- **Attention** : un dépôt GitHub Pages public expose les questions **et les réponses** dans `questions.json`. Ce site est destiné à l'autoévaluation, pas à un examen sécurisé.

## Actualiser les questions

Remplacez `questions.json` par une nouvelle exportation respectant les mêmes champs (`id`, `domain`, `subdomain`, `type`, `level`, `question`, `choices` tableau de quatre propositions, `answer` index de 0 à 3, `explanation`, `source`, `verification`, `note`).

## Confidentialité et limites

Aucun compte ni serveur n'est nécessaire. Les résultats ne sont ni transmis à GitHub ni stockés en ligne par ce code. Les questions réglementaires peuvent devenir obsolètes : vérifiez les sources avant usage professionnel.

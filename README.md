# Pessac Forge : muscu + boxe

Appli d'entraînement autonome, sans serveur. Elle marche aussi sans internet une fois installée.

## Contenu
- Programme sur 3 jours : Jour A (lundi), Jour B (mercredi) et la grosse séance Full body XXL (vendredi, ~1h45-2h : muscu lourde, ~30 min de boxe, cardio doux). Le Jour C reste disponible. Tout est modifiable.
- 17 séances toutes prêtes : full body (XXL, machines, poids libres, express, + boxe), haut / bas du corps, dos + biceps, pecs + triceps, jambes, épaules, bras, push, pull, boxe + cardio, cross-training, abdos. Ajoute-les à ton programme, personnalise-les ou lance-les directement.
- Création de tes propres séances.
- Mode séance : charges proposées d'après ta dernière fois, minuteur de repos avec bip et vibration, bouton « Changer d'exo ».
- 97 exercices (machines, poulies, haltères, barres, poids du corps, boxe, cardio et cross-training) adaptés aux On Air de Pessac et de Mérignac, chacun avec une démonstration animée, les bons gestes et les erreurs à éviter. Recherche, filtres par muscle et par matériel, favoris.
- Créateur de séances : tu choisis tes exercices, les séries, les reps, le repos et le jour, ou tu remplis automatiquement par thème. Séance libre : tu ajoutes les exercices au fur et à mesure, puis tu peux l'enregistrer comme modèle.
- Nutrition : calories et protéines calculées d'après ton profil, compteur de protéines et d'eau, exemple de journée.
- Progrès : poids, mensurations, volume par semaine, force par exercice, historique.
- Photos du physique : face, profil et dos une fois par mois, avec rappel, comparaison avant/après et mode discret. Elles restent sur l'appareil.
- Outils : chrono de rounds de boxe, minuteur, calculateur de disques, max sur 1 rep et pourcentages, checklist du sac de sport.
- En séance : échauffement proposé, notes de réglage machine, détection des records, écran qui reste allumé.
- Coach : marche hors ligne sans rien configurer. En option, réponses libres par IA avec ta propre clé API Anthropic.
- Appli perso (un seul utilisateur) : verrouillage par code PIN facultatif, sauvegarde mensuelle avec rappel, restauration par fichier.
- Planning de la semaine (lundi A, mercredi B, vendredi XXL), bilan de fin de séance avec ressenti et note, courbes de poids et de force, badges.
- Chrono de boxe qui peut annoncer des combos à voix haute.

## Mettre l'appli en ligne (gratuit, avec GitHub Pages)
1. Mets ces fichiers dans un dépôt GitHub.
2. Va dans Settings → Pages → Source : « Deploy from a branch », choisis `main` et `/ (root)`.
3. Ouvre l'adresse donnée (`https://<ton-pseudo>.github.io/<dépôt>/`) sur ton téléphone.
4. iPhone (Safari) : Partager → « Sur l'écran d'accueil ». Android (Chrome) : ⋮ → « Installer l'application ».

## Bon à savoir
- Les données sont enregistrées sur l'appareil (stockage du navigateur). Fais une sauvegarde depuis Profil pour changer de téléphone.
- Le code PIN verrouille l'appli à chaque ouverture. Les données ne sont pas chiffrées pour autant.
- La clé API, si tu en mets une, reste sur l'appareil et n'est envoyée qu'à api.anthropic.com.

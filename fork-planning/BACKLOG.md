# Backlog du fork

Le fork vise à donner à l’opérateur le contrôle du modèle et de l’effort au moment utile, puis à limiter les interruptions dues aux quotas. L’orchestrateur garde des décisions reproductibles en Python. Les modèles interviennent dans les sessions et les revues.

Les estimations ci-dessous couvrent le code, les tests et la documentation. Elles excluent la revue amont et le temps d’observation en usage réel.

| ID    | Travail                                                  | État               | Dépendance                   | Estimation                    |
| ----- | -------------------------------------------------------- | ------------------ | ---------------------------- | ----------------------------- |
| BL-00 | Vérifier les hooks avec l’effort Codex dans `extra_args` | Livré dans le fork |                              | —                             |
| BL-01 | Déclarer `effort` par rôle pour Codex                    | Prochain           | BL-00                        | ½ à 1 jour                    |
| BL-02 | Modifier le couple modèle/effort pour un run             | À cadrer           | BL-01                        | ½ à 1 jour                    |
| BL-03 | Définir des valeurs par skill lancé dans une session     | À cadrer           | BL-02                        | ½ à 2 jours                   |
| BL-04 | Définir et tester le passage au profil suivant sur quota | À cadrer           | BL-01                        | 1 à 2 jours                   |
| BL-05 | Activer la rotation ordonnée entre profils               | À cadrer           | BL-04                        | 2 à 4 jours                   |
| BL-06 | Produire un rapport sur résultats et usage               | Différé            | BL-05                        | 2 à 4 jours                   |
| BL-07 | Expérimenter un choix adaptatif                          | Différé            | BL-06 et données comparables | 3 à 6 jours, plus observation |

## Épic 1 · Configurer une session

- **BL-01.** Utiliser `effort = "high"` dans le rôle Codex et le transmettre au processus lancé. Voir le [cadrage et les critères de recette](BL-01-effort-codex.md).
- **BL-02.** Choisir un rôle et remplacer son couple modèle/effort pour un lancement explicite, sans réécrire la policy du projet. Le plan affiche les valeurs retenues et `resume` les retrouve après redémarrage. Définir d’abord le périmètre des commandes, en commençant par `run`. Repousser les contrôles TUI de saisie tant que la CLI suffit.
- **BL-03.** Sélectionner un couple pour un skill identifié que bmad-loop lance dans une nouvelle session. La priorité proposée est lancement explicite, puis réglage du skill, puis du rôle et de l’adaptateur. Tester le choix avec deux skills d’un même rôle et préciser le comportement des skills appelés dans une session déjà ouverte.

**Point d’arrêt.** Avec BL-01, la policy suffit aux rôles stables. Faire BL-02 si l’on change souvent un réglage avant un run. Faire BL-03 quand on rencontre des cas où plusieurs skills du même rôle ont besoin de choix distincts.

## Épic 2 · Continuer après une limite d’usage

- **BL-04.** Caractériser sur CLI simulées les signaux confirmant l’épuisement d’un quota, les erreurs temporaires et les échecs de configuration ou d’authentification. Réutiliser `usage_limit_action = "relaunch"` et son plafond. Définir le périmètre d’un quota (profil, fournisseur et compte selon le cas), le retour en service et le comportement quand l’heure de réinitialisation est inconnue. Séparer une véritable limite d’usage d’une erreur de lancement. Voir [le mécanisme actuel de rotation de comptes](../docs/plugin-authoring-guide.md#account-rotation).
- **BL-05.** Faire tourner un ensemble ordonné de profils autorisés, par exemple Claude → GPT → Gemini. Sur une limite confirmée, écarter le profil concerné pour sa fenêtre de quota et relancer avec le prochain profil éligible. Conserver le choix, sa raison et la position de rotation dans l’état du run. Au redémarrage, la même sélection peut être reconstruite. Si aucun profil ne peut prendre le relais, mettre le run en pause avec une raison exploitable. Vérifier le profil et ses hooks avant le lancement. Couvrir avec des tests l’épuisement d’un profil, la reprise, le tour complet et les tentatives plafonnées.

**Point d’arrêt.** Livrer d’abord la rotation déterministe et mesurer si elle évite les interruptions. Vérifier avec les mainteneurs l’intérêt et le périmètre avant de préparer une grosse contribution amont.

## Épic 3 · Mesurer, puis décider

- **BL-06.** Produire un rapport par rôle, modèle et effort à partir des runs. Relever les verdicts de revue, les reprises et les signaux d’usage effectivement exposés. Indiquer les quotas inconnus. Comparer des tâches et revues de difficulté comparable. Les volumes de tokens entre fournisseurs ne représentent pas une part de quota commune.
- **BL-07.** Proposer d’abord un classement explicable en mode conseil. Fixer avant l’essai les critères d’éligibilité, le seuil d’observations et la comparaison avec la rotation fixe. Passer au choix automatique opt-in seulement si les résultats sont exploitables et les décisions auditables. Conserver un retour immédiat à la rotation fixe.

## Conditions de livraison communes

Une story définit ses critères vérifiables avant le code. La revue couvre les régressions, les décisions de reprise et les messages vus dans les points d’entrée concernés. Les tests utilisent des CLI simulées ou des sondes sans tour modèle. Mettre à jour la documentation et le changelog pour les changements visibles. Garder les configurations locales et les traces de runs hors des commits.

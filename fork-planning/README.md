# Reprendre le développement du fork avec BMAD

Le premier chantier est **BL-01, déclarer l’effort Codex dans la policy**. Le [backlog](BACKLOG.md) ordonne les travaux suivants et indique quand s’arrêter. Le [cadrage de BL-01](BL-01-effort-codex.md) donne au skill le comportement attendu et les vérifications à faire.

Le correctif de départ, [`ccc63807`](https://github.com/remimarenco/bmad-loop/commit/ccc63807a94fdb404761d31cfe2c17746a4ce024), accepte déjà le réglage existant en `extra_args` et conserve le contrôle de confiance des hooks. Il permet d’utiliser le fork pendant le développement des prochaines fonctions.

## Première session Codex

Ouvrir le clone du fork à sa racine sur la branche `codex/organisation-bmad`. Commencer une nouvelle conversation Codex dans ce dépôt et envoyer :

```text
$bmad-build Traite uniquement BL-01. Lis fork-planning/README.md, fork-planning/BACKLOG.md et fork-planning/BL-01-effort-codex.md, puis applique le workflow. Vérifie les points d’entrée réels et montre le comportement proposé quand effort et extra_args sont tous deux configurés. Crée une branche de travail dédiée. Garde les autres chantiers pour des sessions séparées.
```

Dans un nouveau clone ou worktree où les skills ne sont pas encore installés, lancer depuis sa racine avec Node.js et `uv` disponibles :

```powershell
npx --yes bmad-method@6.12.4 install --directory . --modules bmm --tools codex --communication-language Francais --document-output-language Francais --output-folder _bmad-output --no-shims --yes
```

BMAD 6.12.4 installe ici les skills sous `.agents/skills/` et ses scripts sous `_bmad/`. Ses sorties de travail vont dans `_bmad-output/`. Ces répertoires sont ignorés par Git. Les décisions et critères à partager se conservent dans ce dossier `fork-planning/`.

## Cadence

- Démarrer BL-01 avec `bmad-build`, puis livrer et vérifier ce seul changement. Préparer ensuite BL-02 si les surcharges ponctuelles font gagner du temps.
- Avant BL-04 et BL-05, utiliser `bmad-spec` avec le backlog comme point de départ et décider du contrat de reprise et des signaux de quota par adaptateur. En faire une story à la fois.
- Le backlog sert de suivi initial. Quand plusieurs stories sont approuvées et qu’un suivi automatique devient utile, produire les artefacts BMAD correspondants et vérifier leur précontrôle sur un projet de test.
- Une branche par changement. Pour une contribution amont, reporter seulement les commits du changement sur une branche issue d’`upstream/main`. Vérifier si le correctif de départ est déjà repris en amont et, sinon, le proposer séparément. Voir [les règles de contribution](../CONTRIBUTING.md).
- Utiliser le clone de développement ou un worktree séparé pour les essais. Tester la boucle avec des CLI simulées et laisser les projets déjà en cours sur la version qu’ils utilisent jusqu’au test de la nouvelle version.

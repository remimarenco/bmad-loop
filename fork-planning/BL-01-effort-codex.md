# BL-01 · Effort natif pour Codex

**État** · À cadrer avec `bmad-build`. Le correctif de confiance BL-00 est déjà livré sur le fork.

## Besoin

Un opérateur doit pouvoir configurer le niveau de raisonnement des sessions Codex dans le champ `effort` qui existe déjà dans la policy. Aujourd’hui, la policy le résout par rôle, mais l’adaptateur Codex ne le transmet pas. La configuration de transition utilise `-c model_reasoning_effort=...` dans `extra_args`.

Exemple du comportement attendu après livraison :

```toml
[adapter.dev]
name = "codex"
effort = "high"

[adapter.review]
name = "codex"
effort = "medium"
```

## Critères de recette

1. **Lancement réel.** Avec les valeurs ci-dessus, les arguments effectifs envoyés à Codex contiennent exactement une surcharge d’effort par rôle. Le modèle sélectionné, les arguments de permission effectifs et les hooks gardent leur comportement. Un effort vide laisse Codex utiliser son défaut.
2. **Migration.** Une policy existante utilisant seulement `extra_args` fonctionne encore. Si les deux réglages d’effort sont présents pour le même rôle résolu, la proposition est de signaler un conflit avant le lancement. Confirmer ce contrat en tenant compte des valeurs héritées de l’adaptateur de base. L’erreur nomme le rôle et explique comment migrer.
3. **Précontrôles.** La validation reconnaît l’effort natif Codex et continue de demander le verdict de confiance de Codex. Un argument susceptible de changer la découverte des hooks reste refusé. L’aperçu et le lancement affichent ou utilisent la même valeur résolue.
4. **Reprise et compatibilité.** Un changement d’effort est pris en compte par les contrats de reprise concernés. Traiter explicitement le cas d’un run créé avant le changement. Le comportement d’OpenCode et l’héritage entre adaptateurs sont conservés.
5. **Vérification.** Exercer le chemin d’arguments réellement utilisé sous Windows et sur POSIX avec des CLI simulées. Couvrir également l’héritage par rôle, la migration et le contrôle de confiance. Mettre à jour la référence de configuration et le changelog.

## Points de départ dans le code

- [policy.py](../src/bmad_loop/policy.py) résout déjà le champ par rôle.
- [runsetup.py](../src/bmad_loop/runsetup.py) construit les adaptateurs et calcule la signature de leur configuration. [generic.py](../src/bmad_loop/adapters/generic.py) compose les arguments interactifs.
- [cli.py](../src/bmad_loop/cli.py) contient les contrôles, les aperçus et le diagnostic d’effort ignoré. Vérifier aussi le chemin de lancement du TUI, de `run`, de `sweep` et de la reprise pour repérer les chemins qui construisent leurs propres arguments.
- [codex_trust.py](../src/bmad_loop/codex_trust.py) borne les arguments compatibles avec la découverte des hooks. [core.toml](../src/bmad_loop/data/settings/core.toml) documente le champ visible dans les réglages.
- [tests/test_codex_trust.py](../tests/test_codex_trust.py) couvre le contrôle de confiance. Chercher la couverture existante du lancement générique et de la reprise avant d’ajouter des tests.

La surcharge au lancement, le choix par skill, les quotas et la rotation restent dans les stories suivantes.

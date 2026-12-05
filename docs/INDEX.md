# Index de la documentation

La documentation est en français ; les noms d'API, symboles, logs, branches et identifiants techniques conservent leur orthographe originale.

## Parcours recommandé

Pour reprendre le projet sans mémoire préalable :
1. [../AGENTS.md](../AGENTS.md) — règles permanentes.
2. [STATUS.md](STATUS.md) — état exact de reprise.
3. [HANDOVER.md](HANDOVER.md) — actions immédiates et précautions.
4. [MEMORY.md](MEMORY.md) — contexte historique et connaissances implicites.
5. [ARCHITECTURE.md](ARCHITECTURE.md) — fonctionnement technique.
6. Les documents spécialisés ci-dessous selon la tâche.

## Documents

| Fichier | Rôle | À consulter quand |
|---|---|---|
| [MEMORY.md](MEMORY.md) | Mémoire persistante du projet | une connaissance historique/implicite est nécessaire |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Architecture active, flux, composants, interfaces | modification du code ou analyse technique |
| [DECISIONS.md](DECISIONS.md) | Registre des décisions et approches rejetées | avant de changer une architecture ou réessayer une piste |
| [ROADMAP.md](ROADMAP.md) | Priorités explicites et suggestions séparées | planification |
| [STATUS.md](STATUS.md) | Version, branches, tests, blocages, prochain travail | début et fin de session |
| [KNOWN_ISSUES.md](KNOWN_ISSUES.md) | Problèmes actifs et régressions historiques | debug, release |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Exigences fonctionnelles/techniques traçables | conception et critères d'acceptation |
| [CONVENTIONS.md](CONVENTIONS.md) | Style, logs, Git, versionnement | avant toute contribution |
| [DEVELOPMENT.md](DEVELOPMENT.md) | Environnement, build, packaging, debug | installation d'un poste de dev |
| [TESTING.md](TESTING.md) | Tests manuels, non-régression et résultats connus | validation |
| [HANDOVER.md](HANDOVER.md) | Passation courte pour nouvel agent | reprise après interruption |
| [IED-INTEGRATION.md](IED-INTEGRATION.md) | **Archive historique** de la piste IED patché | uniquement pour comprendre une approche abandonnée |

À la racine :
- [../README.md](../README.md) : vue générale utilisateur/développeur.
- [../CHANGELOG.md](../CHANGELOG.md) : historique de versions reconstitué.
- [../AGENTS.md](../AGENTS.md) : protocole obligatoire pour agents.

## Sources de vérité

- **Comportement compilé** : `CMakeLists.txt` + fichiers qu'il référence.
- **Comportement attendu** : [REQUIREMENTS.md](REQUIREMENTS.md).
- **État de reprise** : [STATUS.md](STATUS.md).
- **Décisions historiques** : [DECISIONS.md](DECISIONS.md).
- **Connaissances non déductibles du code** : [MEMORY.md](MEMORY.md).

Toute divergence doit être consignée dans [KNOWN_ISSUES.md](KNOWN_ISSUES.md) et, si elle affecte la reprise, dans [STATUS.md](STATUS.md).

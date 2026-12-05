# AGENTS.md — IEDSyncTogether

Ce fichier est le point d'entrée obligatoire pour tout agent ou développeur intervenant sur le dépôt.

## Projet

IEDSyncTogether est un plugin SKSE/CommonLibSSE-NG qui synchronise l'état visuel d'Immersive Equipment Displays (IED) entre joueurs Skyrim Together Reborn (STR), via STRPluginMessagingAPI (STRPM). La branche de développement actuelle utilise IED **stock** et isole les displays parasites des proxies STR au niveau du scenegraph.

## Avant toute modification

1. Lire ce fichier.
2. Lire [docs/STATUS.md](docs/STATUS.md).
3. Lire [docs/HANDOVER.md](docs/HANDOVER.md).
4. Consulter [docs/INDEX.md](docs/INDEX.md), puis les documents pertinents.
5. Vérifier `git status --short --branch`, les modifications locales et la branche active.
6. Examiner les décisions existantes dans [docs/DECISIONS.md](docs/DECISIONS.md).
7. Ne jamais supposer que la mémoire d'un assistant remplace la documentation du dépôt.

## Contraintes impératives

- Ne jamais dépendre d'un `ImmersiveEquipmentDisplays.dll` patché : l'environnement de build IED 1.7.4 n'est pas reproductible de façon fiable pour ce projet.
- Utiliser IED stock et ses interfaces publiques/Papyrus ; ne pas ajouter de detours privés IED sans décision explicite.
- Utiliser STRPM/ProxyResolver pour l'identité des proxies distants ; ne pas revenir aux heuristiques de nom, scans `ProcessLists` ou détection opportuniste.
- Ne pas modifier l'inventaire STR pour synchroniser un display.
- Conserver `plugin + local FormID` comme identité cross-client.
- Conserver la matrice de rotation brute 3x3 comme représentation autoritative ; ne pas repasser par des Euler pour le rendu final.
- Les objets `AnimObjectR/L` ont un ownership partagé : AnimSyncTogether rejoue l'animation/GPMA, IEDSyncTogether rend le Custom Item visuel capturé.
- L'isolation NPC Displays ne doit jamais affecter les NPC ordinaires.
- Préserver les modifications locales existantes. Ne pas supprimer, déplacer ou renommer un fichier source sans justification et autorisation adaptées.
- Ne jamais réécrire l'historique, faire de force-push, publier un secret, un token ou des données personnelles.
- Ne pas merger une branche de développement vers `main`, publier une release ou supprimer une branche sans autorisation explicite.

## Versionnement

Consigne permanente du projet :
- correctif ou ajout fonctionnel mineur : incrémenter le dernier nombre ;
- changement structurel fonctionnel conséquent : incrémenter le deuxième nombre et remettre le patch à 0 ;
- une modification purement documentaire ne change pas la version logicielle.
La version de référence du build est celle de `CMakeLists.txt`.

## Build

Environnement connu : Windows, CMake >= 3.24, C++23, vcpkg, CommonLibSSE-NG.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build-vortex.ps1
```

Le script lit la version depuis `CMakeLists.txt` et produit normalement `dist/IEDSyncTogether-vX.Y.Z.zip`.

## Validation

Il n'existe pas de suite automatisée confirmée. Ne jamais présenter un scénario non exécuté comme réussi. La stratégie et les résultats connus sont dans [docs/TESTING.md](docs/TESTING.md).

## Documentation à maintenir

- [docs/MEMORY.md](docs/MEMORY.md) : connaissances durables non évidentes dans le code.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) : architecture et flux.
- [docs/DECISIONS.md](docs/DECISIONS.md) : décisions/ADR.
- [docs/ROADMAP.md](docs/ROADMAP.md) : priorités.
- [docs/STATUS.md](docs/STATUS.md) : état de reprise.
- [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md) : problèmes actifs/résolus.
- [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) : exigences attendues.
- [docs/CONVENTIONS.md](docs/CONVENTIONS.md) : conventions.
- [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) : environnement et build.
- [docs/TESTING.md](docs/TESTING.md) : validation.
- [docs/HANDOVER.md](docs/HANDOVER.md) : passation immédiate.
- [CHANGELOG.md](CHANGELOG.md) : historique significatif.

## Pendant le développement

Respecter les décisions validées, limiter les changements au besoin demandé, consigner toute décision nouvelle, toute erreur significative et tout risque de régression. Ne pas répéter une approche rejetée sans nouvelle justification documentée. Mettre à jour la documentation en même temps que le comportement.

## Fin de session

Avant de considérer une tâche terminée :
1. vérifier le diff et l'état Git ;
2. exécuter les validations pertinentes lorsque possible ;
3. mettre à jour `STATUS.md` et `HANDOVER.md` ;
4. mettre à jour `MEMORY.md`, `DECISIONS.md`, `KNOWN_ISSUES.md`, `ROADMAP.md`, les exigences et l'architecture selon les changements ;
5. mettre à jour `CHANGELOG.md` lorsque pertinent ;
6. fournir un bilan des modifications, tests réellement exécutés, limites et prochaines actions.

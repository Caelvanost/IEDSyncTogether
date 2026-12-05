# Roadmap

Les tâches sont séparées entre **demandes/engagements explicites** et **suggestions** afin de ne pas transformer une idée en exigence.

## Priorité immédiate — explicite

### R1 — Valider IEDSyncTogether 0.10.2

Statut : à faire.

But : confirmer le correctif de l'ownership transient Helmet Toggle après l'échec observé en 0.10.1.

Critères :
- Player1 retire le casque ;
- Player2 rejoue l'animation via AnimSync ;
- le visuel du casque apparaît en main sur `AnimObjectR/L` ;
- le transient disparaît à la fin ;
- le casque persistant apparaît une seule fois à la ceinture ;
- le chemin inverse de remise du casque fonctionne ;
- aucun doublon ne reste en main/ceinture ;
- les NPC ordinaires conservent leurs NPC Displays ;
- les favoris du proxy restent limités à l'état distant autoritatif.

Voir [TESTING.md](TESTING.md).

### R2 — Ne pas merger v0.10.x avant validation

Statut : contrainte active.

`dev/autonomous-proxy-renderer` ne doit pas être mergée vers `main` uniquement parce qu'elle compile. Une validation en jeu est requise et le merge nécessite l'autorisation explicite du propriétaire du projet.

## Court terme — explicite/historique

### R3 — Robustesse avant 1.0.0

Scénarios déjà identifiés comme nécessaires :
- reconnexion STR ;
- changements de cellule ;
- save/load ;
- mort/respawn ;
- sessions longues ;
- plus de deux joueurs.

La couverture actuelle est insuffisante pour revendiquer 1.0.0.

### R4 — Consolider la compatibilité AnimSyncTogether

Vérifier la combinaison publiée utilisée en pratique, notamment AnimSyncTogether 0.12.1 ou version ultérieure explicitement testée.

## Dette technique — recommandée, non encore autorisée comme suppression

### R5 — Décider du sort des sources legacy hors CMake

Fichiers concernés :
- `Config.*` ;
- `UdpTransport.*` ;
- `StrTransport.*` ;
- `SyncService.*` ;
- `ProxyResolver.*` ;
- `StrServerDiscovery.*`.

Proposition : après confirmation qu'aucune branche active ne les réutilise, les déplacer vers une archive documentaire ou les supprimer dans une PR dédiée. Ne pas le faire silencieusement.

### R6 — Nettoyer les métadonnées 0.3.1 obsolètes

`vcpkg.json`, `fomod/info.xml`, `fomod/ModuleConfig.xml` contiennent encore 0.3.1.

Avant modification, décider si :
- ces fichiers restent supportés et doivent suivre la version CMake ;
- ou s'ils sont officiellement archivés.

### R7 — Retirer ou déprécier l'ancienne ABI slot override

`include/IEDSyncTogether/Interface.h` et `IEDST_QuerySlotOverride` sont des restes de la piste IED patché. L'export retourne `kNotRemote`.

Proposition : décider explicitement si une compatibilité externe impose de les conserver.

### R8 — Tests automatisés

Suggestion : extraire des tests purs pour :
- `FormIdentity` encode/decode ;
- `LocalIEDState` encode/decode ;
- stabilité du tri/déduplication ;
- règles de matching scenegraph simulables.

La partie Skyrim/IED restera majoritairement manuelle.

## Moyen terme — suggestions

- Instrumenter des compteurs de watchdog pour détecter les corrections anormalement fréquentes.
- Documenter une matrice de compatibilité par versions IED/STRPM/AnimSync effectivement testées.
- Ajouter une CI Windows si l'environnement CommonLibSSE/vcpkg est stabilisé.
- Formaliser le protocole wire si d'autres plugins doivent le consommer.

## Long terme

Objectif 1.0.0 seulement lorsque :
- l'architecture v0.10.x est stable ;
- les scénarios de robustesse sont validés ;
- les problèmes bloquants sont clos ;
- la documentation et le package correspondent au code réellement publié.

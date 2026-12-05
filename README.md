# IEDSyncTogether

IEDSyncTogether est un plugin SKSE/CommonLibSSE-NG qui synchronise les displays d'[Immersive Equipment Displays (IED)](https://www.nexusmods.com/skyrimspecialedition/) entre joueurs Skyrim Together Reborn (STR) en s'appuyant sur STRPluginMessagingAPI (STRPM).

> **État du dépôt** : `main` contient la v0.9.0 validée/public beta. Le développement v0.10.x est sur `dev/autonomous-proxy-renderer`. La dernière version du code de cette branche est **0.10.2** et doit encore être validée en jeu après le correctif des objets transients `AnimObjectR/L`. Voir [docs/STATUS.md](docs/STATUS.md).

## Objectif

IEDSyncTogether transmet l'état IED autoritatif du joueur local puis le reproduit sur le proxy STR correspondant sans modifier l'inventaire du proxy. Le rendu distant conserve l'identité de formulaire, le nœud d'attache et les transforms exacts capturés.

La branche v0.10.x ajoute une isolation spécifique aux proxies : IED NPC Displays peut rester activé globalement pour les NPC ordinaires, tandis que les displays locaux non présents dans l'état distant sont masqués uniquement sur les proxies STR suivis.

## Fonctionnalités actuelles

- capture des 19 slots officiels IED via `IED.GetSlottedForm` ;
- capture des objets scenegraph IED `OBJECT ... [FormID]` ;
- identité cross-client `plugin + local FormID` ;
- sérialisation des slots, Custom Items, visibilité, nœuds, position, matrice 3x3 et scale ;
- transport STRPM fiable et ordonné sur `strpm.iedsynctogether.state.v1` ;
- résolution du proxy via l'API publique STRPM ProxyResolver ;
- rendu distant par Custom Items IED appartenant à `IEDSyncTogether.esp` ;
- watchdog de transform à 100 ms ;
- isolation scenegraph des NPC Displays parasites sur les proxies ;
- support des Custom Items persistants, notamment Helmet Toggle à la ceinture ;
- en v0.10.2, rendu par IEDSyncTogether du visuel transient `AnimObjectR/L` pendant qu'AnimSyncTogether rejoue l'animation/GPMA.

## Prérequis connus

Environnement de validation principal :
- Skyrim SE 1.6.1170 ;
- SKSE 2.2.6 ;
- Skyrim Together Reborn 1.8.0 ;
- Immersive Equipment Displays 1.7.4 **stock** ;
- STRPluginMessagingAPI v0.8.2 ou version compatible disposant de ProxyResolver ;
- AnimSyncTogether lorsque la synchronisation Helmet Toggle/GPMA est utilisée.

Les versions ci-dessus décrivent l'environnement réellement utilisé pendant le développement ; elles ne constituent pas une promesse de compatibilité avec toute autre combinaison.

## Installation

Le package produit par le build contient :
- `Data/SKSE/Plugins/IEDSyncTogether.dll` ;
- `Data/IEDSyncTogether.esp`, plugin marqueur minimal généré par le script.

Installer le ZIP via le gestionnaire de mods habituel sur **les deux clients**. IED doit rester une installation stock. La v0.10.x ne nécessite plus de désactiver IED NPC Displays.

## Configuration et utilisation

Le flux actif v0.10.x ne lit pas l'ancien `config/IEDSyncTogether.ini` et n'utilise plus l'ancien transport UDP. Ce fichier est conservé comme artefact historique ; voir [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md).

Au lancement, le plugin initialise le renderer, charge STRPM, enregistre le canal de synchronisation puis démarre la capture locale. Le journal est écrit dans :

```text
Documents\My Games\Skyrim Special Edition\SKSE\IEDSyncTogether.log
```

Marqueurs utiles :

```text
IEDSyncTogether vX.Y.Z loading
STRPM adapter started
REMOTE IED SLOT queued
REMOTE IED CUSTOM queued
REMOTE IED WATCHDOG acquired
REMOTE IED WATCHDOG corrected
REMOTE IED ISOLATION suppressed
REMOTE IED RENDER queued: ... npcDisplayIsolation=1
```

## Helmet Toggle / AnimSyncTogether

Le modèle de responsabilité v0.10.2 est volontairement partagé :

```text
Animation / GPMA / OffsetGPMA
  → AnimSyncTogether / OAR

Visuel transient du casque sur AnimObjectR/L
  → IEDSyncTogether

Display persistant du casque à la ceinture
  → IEDSyncTogether
```

La v0.10.1 publiée avait correctement isolé les NPC Displays mais pouvait laisser la main vide sur le proxy pendant le retrait du casque. La v0.10.2 restaure le rendu du Custom Item transient côté IEDSyncTogether ; ce correctif reste à valider en jeu.

## Compilation et packaging

Prérequis de développement : Windows, CMake >= 3.24, compilateur C++23, vcpkg et CommonLibSSE-NG.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build-vortex.ps1
```

Par défaut, le script cherche vcpkg via `$env:VCPKG_ROOT`, puis `C:\dev\vcpkg`.

Archive attendue :

```text
dist/IEDSyncTogether-v0.10.2.zip
```

Aucun `ImmersiveEquipmentDisplays.dll` modifié ne doit être distribué.

## Compatibilité et limites

- IED doit rester stock.
- Le comportement actuel dépend de l'API Papyrus publique d'IED et de STRPM/ProxyResolver.
- Les modules historiques UDP/ancien STR transport présents dans `src/` ne font plus partie du graphe CMake actif.
- Les anciens fichiers `integration/ied-dev/*` décrivent une piste de patch IED abandonnée et ne doivent pas servir de procédure de build.
- Les tests >2 joueurs, longues sessions, mort/respawn, save/load et certains changements de cellule restent insuffisamment couverts.

## Documentation développeur

Commencer par [AGENTS.md](AGENTS.md), puis :
- [Index documentaire](docs/INDEX.md)
- [État actuel](docs/STATUS.md)
- [Passation](docs/HANDOVER.md)
- [Mémoire persistante](docs/MEMORY.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Décisions](docs/DECISIONS.md)
- [Exigences](docs/REQUIREMENTS.md)
- [Développement](docs/DEVELOPMENT.md)
- [Tests](docs/TESTING.md)
- [Problèmes connus](docs/KNOWN_ISSUES.md)
- [Roadmap](docs/ROADMAP.md)
- [Changelog](CHANGELOG.md)

## Licence

MIT. Voir [LICENSE](LICENSE).

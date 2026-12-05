# Architecture technique

## Périmètre

Ce document décrit l'architecture **réellement compilée** par `CMakeLists.txt` sur la branche fonctionnelle `dev/autonomous-proxy-renderer` v0.10.2. Les fichiers présents dans le dépôt mais absents du graphe CMake sont distingués explicitement.

## Graphe de build actif

`CMakeLists.txt` compile actuellement :

```text
src/main.cpp
src/FormIdentity.cpp/.h
src/IEDBridge.cpp/.h
src/LocalIEDState.cpp/.h
src/LocalCaptureProbe.cpp/.h
src/RemoteIEDRenderer.cpp/.h
src/STRPMAdapter.cpp/.h
include/IEDSyncTogether/Interface.h
include/STRPluginMessagingAPI/STRPluginMessagingAPI.h
```

Dépendance CMake : `CommonLibSSE` via CommonLibSSE-NG.

## Vue d'ensemble

```mermaid
flowchart LR
    IED[IED stock] -->|GetSlottedForm + scenegraph| Capture[LocalCaptureProbe]
    Capture --> State[LocalIEDState]
    State -->|encode| Payload[IEDST_LOCAL_STATE_V1]
    Payload -->|reliable + ordered| STRPM[STRPluginMessagingAPI]
    STRPM -->|ConnectionID| Resolver[ProxyResolver API STRPM]
    Resolver --> Proxy[Remote STR proxy]
    State --> Renderer[RemoteIEDRenderer]
    Proxy --> Renderer
    Renderer -->|Papyrus Custom Item API| IED
    Renderer -->|100 ms| Graph[Proxy scenegraph]
    Graph -->|transform correction + isolation| Proxy
```

## Cycle de vie

### Chargement

`src/main.cpp::SKSEPluginLoad` :
1. initialise le log `IEDSyncTogether.log` ;
2. initialise SKSE ;
3. enregistre `OnSKSEMessage`.

Au message `kDataLoaded` :
1. `RemoteIEDRenderer::Start()` démarre le watchdog ;
2. `STRPMAdapter::Start()` charge STRPM et enregistre le canal ;
3. `LocalCaptureProbe::SetStateChangedHandler()` relie capture et transport ;
4. `LocalCaptureProbe::Start()` démarre la capture.

Au message `kPreLoadGame` :
- `STRPMAdapter::Reset()` efface états distants et demande le reset renderer ;
- `LocalCaptureProbe::Reset()` efface la dernière capture.

## Capture locale

### IEDBridge

Fichiers : `src/IEDBridge.cpp/.h`.

Responsabilités actives :
- vérifier la présence de `ImmersiveEquipmentDisplays.dll` ;
- lancer 19 appels Papyrus asynchrones `IED.GetSlottedForm(player, slot)` ;
- convertir les formulaires en `FormIdentity`.

`IEDBridge::SetActorBlocked` existe encore mais n'est pas nécessaire au flux v0.10.x documenté. La stratégie d'isolation active ne repose pas sur `AddActorBlock`.

### LocalCaptureProbe

Fichiers : `src/LocalCaptureProbe.cpp/.h`.

Cadence : `kCaptureInterval = 400 ms`.

Après capture des slots :
- construit un tableau des FormID runtime des 19 slots ;
- parcourt `PlayerCharacter::Get3D1(false)` ;
- identifie les nœuds dont le nom contient `OBJECT ... [FormID]` ;
- classe un objet en slot s'il correspond à un formulaire slotté, sinon en Custom Item ;
- capture visibilité, noms de nœuds, position, matrice 3x3 et scale ;
- quantifie les floats à 0,001 ;
- trie et déduplique ;
- encode l'état ;
- publie uniquement si le payload a changé.

## Modèle de données

### FormIdentity

`src/FormIdentity.h` :

```cpp
struct FormIdentity {
    std::string plugin;
    std::uint32_t localFormID;
};
```

Raison : un FormID runtime complet n'est pas portable entre deux clients. `ResolveFormIdentity` reconstruit le FormID local à partir du plugin chargé.

### CapturedIEDObject

`src/LocalIEDState.h` contient :
- `IEDObjectKind kind` ;
- `FormIdentity form` ;
- slot optionnel ;
- visibilité ;
- `objectNode`, `attachmentNode`, `anchorNode` ;
- position [3] ;
- matrice de rotation [9] ;
- scale.

### LocalIEDState

Contient :
- `SlotState` = 19 `optional<FormIdentity>` ;
- liste des `CapturedIEDObject`.

### Wire format

`src/LocalIEDState.cpp` utilise l'en-tête :

```text
IEDST_LOCAL_STATE_V1
```

Les chaînes sont encodées en hex pour éviter les ambiguïtés de séparateur. Le format est interne au projet et n'est pas présenté comme protocole public stable.

## Transport STRPM

Fichiers : `src/STRPMAdapter.cpp/.h`.

Canal :

```text
strpm.iedsynctogether.state.v1
```

Caractéristiques :
- `TargetKind::kAllPlayers` ;
- flags `kMessageReliable | kMessageOrdered` ;
- retry : 1 seconde ;
- heartbeat complet : 10 secondes ;
- état courant gardé pending tant qu'un envoi échoue ;
- nom local envoyé via `setLocalDisplayName` ;
- ConnectionID local rafraîchi via STRPM.

STRPM est chargé dynamiquement depuis `STRPluginMessagingAPI.dll`.

## Résolution des proxies

Le chemin actif utilise `STRPM::ProxyResolverInterface` :
- requête de l'interface publique ;
- listener de mapping ;
- résolution `ConnectionID → ProxyFormID` ;
- application sur la game task queue.

Ne pas remplacer par `src/ProxyResolver.cpp` : ce fichier appartient à une génération historique et n'est pas dans le graphe CMake actuel.

## Renderer distant

Fichiers : `src/RemoteIEDRenderer.cpp/.h`.

### Création

Pour chaque slot visible ou Custom Item :
1. résout le formulaire local via `ResolveFormIdentity` ;
2. détermine le node et le mode d'attache ;
3. crée/configure un Custom Item acteur via les appels Papyrus IED :
   - `CreateItemActor` ;
   - `SetItemFormActor` ;
   - `SetItemAttachmentModeActor` ;
   - `SetItemNodeActor` ;
   - `SetItemLeftWeaponActor` si nécessaire ;
   - `SetItemEnabledActor` ;
4. appelle `IED.Evaluate` ;
5. enregistre un `TrackedRemoteObject`.

Les items sont sous la clé `IEDSyncTogether.esp`.

### Transform autoritatif

Le renderer applique directement :

```cpp
object->local.translate
object->local.rotate
object->local.scale
```

puis met à jour world data/bound.

Aucune reconstruction Euler ne doit être introduite dans ce chemin.

## Watchdog

Cadence : 100 ms.

Pour chaque proxy suivi :
1. collecte les objets IED du scenegraph ;
2. associe chaque objet attendu par :
   - FormID résolu ;
   - nom du parent d'attache ;
   - score de proximité du transform ;
3. garde une instance attendue visible ;
4. corrige le transform si nécessaire ;
5. application-cull les objets restants.

Les objets culled par IEDSyncTogether sont conservés dans `TrackedProxyState::suppressedNodes` afin de pouvoir les restaurer au `ClearProxy`.

## Isolation NPC Displays

Cette couche répond au fait qu'IED voit les proxies STR comme des NPC ordinaires.

Portée :
- uniquement les proxies présents dans `_trackedProxies` ;
- jamais les NPC ordinaires ;
- aucun patch IED ;
- aucune désactivation globale de NPC Displays.

L'isolation masque les nœuds IED non présents dans l'état distant autoritatif.

## AnimSyncTogether / Helmet Toggle

Quand `AnimSyncTogether.dll` est chargé, les parents suivants sont exemptés de l'isolation des objets non attendus :

```text
OBJECT P AnimObjectR
OBJECT R AnimObjectR
OBJECT P AnimObjectL
OBJECT R AnimObjectL
```

En v0.10.2 :
- AnimSyncTogether : animation/GPMA/OffsetGPMA ;
- IEDSyncTogether : visuel Custom Item transient capturé ;
- IEDSyncTogether : display persistant à la ceinture.

Cette distinction est documentée dans [DECISIONS.md](DECISIONS.md).

## Nettoyage

`RemoteIEDRenderer::ClearProxy` :
- restaure les nodes culled qu'il suivait ;
- efface signatures et état suivi ;
- supprime les Custom Items acteur appartenant à `IEDSyncTogether.esp` ;
- demande une nouvelle évaluation IED.

`Reset` applique ce nettoyage à tous les proxies suivis.

## API C historique

`include/IEDSyncTogether/Interface.h` et les exports de `main.cpp` exposent encore `IEDST_QuerySlotOverride`.

Dans le code v0.10.2 actif, cet export retourne toujours `kNotRemote`. Il provient d'une ancienne tentative d'intégration IED patchée et n'est pas le mécanisme de synchronisation actuel. Voir [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

## Fichiers historiques hors build actif

Présents dans le dépôt mais absents de `add_commonlibsse_plugin` :

| Fichiers | Ancienne responsabilité | Statut |
|---|---|---|
| `src/Config.*` | INI et transport configurable | dormant |
| `src/UdpTransport.*` | UDP/LAN, discovery, relay | abandonné |
| `src/StrTransport.*` | ancienne abstraction STRPM | remplacé par `STRPMAdapter` |
| `src/SyncService.*` | ancien orchestration slot-only | remplacé |
| `src/ProxyResolver.*` | heuristiques locales de proxy | remplacé par ProxyResolver STRPM |
| `src/StrServerDiscovery.*` | découverte serveur | historique |
| `config/IEDSyncTogether.ini` | config ancienne architecture | non utilisée par le build actif |
| `fomod/*` | packaging v0.3.1 | obsolète, non utilisé par `build-vortex.ps1` |
| `integration/ied-dev/*` | patch IED expérimental | abandonné |

Ils sont conservés pour historique tant qu'une suppression n'est pas explicitement décidée.

## Packaging

`build-vortex.ps1` :
- configure CMake avec le toolchain vcpkg ;
- compile ;
- cherche `IEDSyncTogether.dll` ;
- génère un ESP TES4 minimal ;
- package DLL + ESP ;
- crée `dist/IEDSyncTogether-v<version>.zip`.

Le script ne package ni l'ancien INI, ni le FOMOD historique, ni un DLL IED.

## Persistance

IEDSyncTogether conserve son état réseau/runtime en mémoire. Il n'implémente pas de base de données ou fichier de persistance propre.

IED, via son API Custom Item, peut conserver des configurations dans la sauvegarde ; le renderer nettoie ses items acteur au clear/reset. Toute évolution de persistance doit être testée spécifiquement sur save/load.

## Points d'extension

- enrichissement du format d'état : `LocalIEDState` + encode/decode ;
- nouvelle logique de capture : `LocalCaptureProbe` ;
- transport/résolution : `STRPMAdapter` ;
- règles de rendu/isolation : `RemoteIEDRenderer`.

Toute modification de ces points doit être tracée dans [DECISIONS.md](DECISIONS.md) si elle change une règle architecturale.

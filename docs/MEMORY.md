# Mémoire persistante du projet

## But de ce document

Ce fichier conserve les connaissances durables qui ne sont pas suffisamment évidentes dans le code. Il doit permettre à un nouvel agent de comprendre pourquoi l'architecture actuelle existe sans accès aux anciennes conversations.

## Sources utilisées pour cette reconstruction

Informations disponibles :
- historique de conversation du projet fourni au contexte actuel ;
- dépôt GitHub `Caelvanost/IEDSyncTogether`, branches, code et historique Git accessibles ;
- README et documentation existants ;
- résultats de tests et logs discutés dans les sessions précédentes.

Informations **non disponibles** pendant cette restructuration :
- état du working tree local sur le PC utilisateur ;
- mémoire locale d'une installation Codex ;
- fichiers locaux non poussés/non joints ;
- contenu des pages Nexus et URL Nexus exacte ;
- historique exhaustif de toutes les versions antérieures au dépôt observable.

Ces absences ne doivent jamais être comblées par supposition.

## Contexte et évolution

IEDSyncTogether est né pour synchroniser l'état visuel d'Immersive Equipment Displays entre joueurs Skyrim Together. Les premières expérimentations ont utilisé un transport UDP/LAN et des mécanismes locaux de découverte/proxy. Cette architecture a progressivement été remplacée par STRPluginMessagingAPI.

Le tournant architectural majeur a été de séparer :
1. capture autoritative de l'état IED du joueur local ;
2. transport de cet état via STRPM ;
3. résolution explicite du proxy STR distant via ProxyResolver ;
4. reproduction du display sur ce proxy.

Depuis la branche `strpm`, l'ancien UDP/LAN n'est plus le chemin actif. Les fichiers correspondants restent présents dans `src/` mais ne sont pas compilés par le CMake actuel.

## Connaissances validées

### Identité cross-client

Un FormID runtime complet n'est pas stable entre deux load orders. L'identité utilisée sur le wire est donc :
- nom de plugin ;
- local FormID.

`FormIdentity.cpp` reconstruit ensuite le formulaire côté réception.

### Transforms

Les premières versions ont rencontré des problèmes de rotation/placement. La solution validée est de capturer et transmettre directement :
- position locale XYZ ;
- matrice de rotation brute 3x3 ;
- scale.

Le rendu final ne doit pas repasser par une reconstruction Euler. Le watchdog restaure ces valeurs directement sur `NiAVObject::local`.

### Capture IED

Les 19 slots standards proviennent de `IED.GetSlottedForm`. La capture scenegraph parcourt le 3D du joueur et collecte les objets dont le nom correspond à `OBJECT ... [FormID]`, ce qui permet aussi de capturer des Custom Items.

### Transport

Le canal actif est `strpm.iedsynctogether.state.v1`. Les messages sont fiables et ordonnés. Un état modifié reste pending si le transport échoue ; retry toutes les 1 s et heartbeat complet toutes les 10 s.

### Proxy identity

Utiliser l'API publique STRPM ProxyResolver. Les scans de `ProcessLists`, comparaisons de noms d'acteurs et heuristiques de FormID dynamique ont été abandonnés car ils sont fragiles.

### Rendu distant

IEDSyncTogether demande à IED stock de créer ses propres Custom Items acteur sous la clé `IEDSyncTogether.esp`, puis le watchdog retrouve l'objet scenegraph et impose le transform capturé.

### Isolation NPC Displays

Problème : avec NPC Displays activé, IED traite un proxy STR comme un NPC normal et peut afficher des objets calculés depuis l'état local du proxy.

Solution v0.10.x : ne pas désactiver IED globalement et ne pas patcher IED. Le watchdog parcourt uniquement les proxies suivis, conserve les objets correspondant à l'état distant et application-cull les autres. Les NPC ordinaires restent intacts.

Cette solution a été testée avec deux clients : les inventaires/displays des NPC normaux restaient visibles et les proxies n'affichaient que les favoris distants attendus.

### Helmet Toggle / AnimSyncTogether

Historique important :
- v0.9.1 a délégué entièrement les Custom Items `AnimObjectR/L` à AnimSync/OAR pour éviter un doublon ;
- v0.10.1 a exempté `AnimObjectR/L` de l'isolation NPC Displays ;
- test des versions publiées IEDSync 0.10.1 + AnimSync 0.12.1 : l'animation était rejouée sur Player2 mais aucun objet ARMOR n'était créé dans la main ;
- diagnostic : AnimSync synchronise l'animation/GPMA, mais ne garantit pas la création du visuel IED Custom Item ;
- v0.10.2 retire donc le filtre de délégation : IEDSync rend à nouveau le visuel transient capturé, tandis qu'AnimSync conserve l'animation.

La v0.10.2 doit encore être validée en jeu après ce correctif.

## Approches rejetées ou abandonnées

### Patch d'Immersive Equipment Displays

Une branche expérimentale `feature/proxy-ied-isolation` a tenté d'ajouter un bridge directement dans IED 1.7.4. Cette piste est abandonnée : l'environnement de build d'IED n'est pas reproductible de façon fiable pour le projet. Ne pas réintroduire cette dépendance.

Les fichiers `integration/ied-dev/*` et [IED-INTEGRATION.md](IED-INTEGRATION.md) sont conservés comme historique, pas comme procédure active.

### `IED.AddActorBlock` comme solution générale

Trop large pour le besoin : il bloque également les Custom Items qu'IEDSyncTogether veut créer. Il ne convient pas à l'isolation sélective actuelle.

### Detours/hooks privés IED

Des expérimentations antérieures ont provoqué des crashes. La politique actuelle est d'utiliser les API publiques et le scenegraph accessible via CommonLibSSE-NG.

### Transport UDP/LAN custom

Remplacé par STRPM. Le code historique est conservé mais hors graphe de build.

### Désactivation globale de NPC Displays

C'était un contournement de test, pas le comportement final souhaité. Depuis v0.10.x, NPC Displays doit pouvoir rester activé.

## Préférences et exigences de développement

- Documentation du projet en français ; identifiants techniques inchangés.
- Réponses et diagnostics techniques précis, sans masquer les incertitudes.
- Publier les changements de développement sur le dépôt du projet conformément à la consigne permanente, sans force-push ni réécriture d'historique.
- Versionnement : patch pour correctif/feature mineure ; deuxième nombre pour changement structurel fonctionnel conséquent.
- Ne pas merger une branche expérimentale vers `main` avant validation en jeu et demande explicite.
- Préserver les traces historiques utiles au debug ; ne pas supprimer une approche remplacée de la mémoire documentaire.

## Environnement utilisateur connu

Environnement principal utilisé pendant les tests :
- Visual Studio 18 2026 / MSVC 14.51 ;
- Skyrim SE 1.6.1170 ;
- SKSE 2.2.6 ;
- Skyrim Together Reborn 1.8.0 ;
- IED 1.7.4 ;
- Vortex ;
- Player1 Windows 11 ;
- Player2 Windows 10.

Ces données décrivent l'environnement observé, pas des garanties universelles.

## Branches historiques importantes

- `main` : v0.9.0 public beta validée.
- `fix/helmet-toggle-ownership` : v0.9.1.
- `dev/autonomous-proxy-renderer` : v0.10.x, base fonctionnelle actuelle.
- `feature/proxy-ied-isolation` : tentative abandonnée de patch IED ; ne pas merger.
- `strpm` : transition STRPM ayant servi de base à v0.9.0.
- `lan`, `udp`, `strpm-local-capture-backup`, `strpm-v0.5-local-capture` : historique/backup.

Aucune de ces branches ne doit être supprimée pendant une simple opération documentaire.

## Règle de reprise

En cas de contradiction entre une ancienne conversation et le code actuel :
1. le code compilé décrit ce qui est implémenté ;
2. [REQUIREMENTS.md](REQUIREMENTS.md) décrit ce qui est attendu ;
3. [DECISIONS.md](DECISIONS.md) explique pourquoi ;
4. [STATUS.md](STATUS.md) indique ce qui est actuellement validé ou non.

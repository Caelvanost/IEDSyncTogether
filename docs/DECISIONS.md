# Registre des décisions

Format inspiré des ADR. Les décisions remplacées sont conservées.

## ADR-001 — Transport UDP/LAN custom

- **Date** : historique antérieur à la transition STRPM ; date exacte non reconstituée.
- **Statut** : remplacée.
- **Contexte** : les premières versions devaient échanger l'état IED entre deux clients.
- **Décision** : implémenter un transport UDP avec découverte/relay.
- **Conséquences** : code encore visible dans `src/UdpTransport.*`, `src/Config.*`, `optional/RelayHost`.
- **Remplacée par** : ADR-002.
- **Références** : branches `udp`, `lan`.

## ADR-002 — Utiliser STRPluginMessagingAPI pour le transport

- **Date** : 2026-08, transition branche `strpm`.
- **Statut** : acceptée.
- **Problème** : éviter un réseau parallèle, le port forwarding et les divergences avec la session STR.
- **Décision** : transporter l'état sur STRPM.
- **Justification** : STRPM fournit l'identité de connexion et une couche fiable/ordonnée intégrée à STR.
- **Conséquences** : ancien UDP hors build actif ; canal actuel `strpm.iedsynctogether.state.v1`.
- **Références** : `src/STRPMAdapter.*`, merge `ad4710a6`.

## ADR-003 — Utiliser ProxyResolver STRPM comme source d'identité

- **Date** : 2026-08-19.
- **Statut** : acceptée.
- **Problème** : un proxy STR est dynamique et ne doit pas être deviné par nom/FormID.
- **Décision** : utiliser l'API publique `ProxyResolverInterface`.
- **Alternatives rejetées** : scan `ProcessLists`, comparaison de noms, heuristiques d'acteurs.
- **Conséquences** : `src/ProxyResolver.*` historique n'est plus compilé.
- **Références** : v0.7.0, `src/STRPMAdapter.*`.

## ADR-004 — Identité de formulaire `plugin + local FormID`

- **Date** : mise en place avant le renderer v0.7 ; date exacte non reconstituée.
- **Statut** : acceptée.
- **Problème** : les FormID runtime complets dépendent du load order.
- **Décision** : transmettre le plugin et le local FormID, puis résoudre localement.
- **Conséquences** : les deux clients doivent disposer des plugins/formulaires nécessaires.
- **Références** : `src/FormIdentity.*`.

## ADR-005 — Matrice 3x3 brute comme rotation autoritative

- **Date** : 2026-08-20, v0.8.0 ; corrections préparatoires v0.7.2-v0.7.4.
- **Statut** : acceptée.
- **Problème** : reconstruction de rotations/anchors imprécise.
- **Décision** : capturer et appliquer directement la matrice locale 3x3, la position et le scale.
- **Alternatives** : conversion/reconstruction Euler, corrigée puis abandonnée pour le rendu final.
- **Conséquences** : le format wire transporte 9 floats de rotation ; le watchdog écrit dans `NiAVObject::local`.
- **Références** : `f301939e`, `d856eda9`, `src/LocalCaptureProbe.cpp`, `src/RemoteIEDRenderer.cpp`.

## ADR-006 — Rendre les displays distants via l'API publique Custom Item d'IED

- **Date** : 2026-08-20, v0.9.0.
- **Statut** : acceptée.
- **Décision** : IEDSyncTogether crée des Custom Items acteur sous `IEDSyncTogether.esp`, laisse IED charger/attacher le modèle, puis corrige le transform scenegraph.
- **Justification** : réutiliser la logique de modèles/attach d'IED sans patch binaire.
- **Conséquences** : dépendance à IED stock et à son API Papyrus.
- **Références** : `src/RemoteIEDRenderer.cpp`, commit `37616c03`.

## ADR-007 — Watchdog de transform à 100 ms

- **Date** : 2026-08-20, v0.9.0.
- **Statut** : acceptée.
- **Problème** : IED peut réévaluer un objet et rétablir son transform par défaut.
- **Décision** : suivre les objets distants et réappliquer le transform lorsqu'un delta est observé.
- **Conséquences** : travail game-thread périodique ; aucun trafic réseau supplémentaire.
- **Références** : `src/RemoteIEDRenderer.cpp`, `b742bd7d`.

## ADR-008 — Déléguer entièrement les Custom Items `AnimObjectR/L` à AnimSync

- **Date** : 2026-08-20, v0.9.1.
- **Statut** : remplacée.
- **Contexte** : un doublon de casque pouvait apparaître pendant Helmet Toggle si AnimSync/OAR et IEDSync rendaient le même objet.
- **Décision initiale** : filtrer ces Custom Items à la réception lorsque `AnimSyncTogether.dll` est chargé.
- **Résultat observé** : avec les versions publiées IEDSync 0.10.1 + AnimSync 0.12.1, Player2 rejouait l'animation mais la main restait vide.
- **Cause** : AnimSync synchronise l'animation/GPMA mais ne garantit pas la création du visuel IED ARMOR.
- **Remplacée par** : ADR-012.
- **Références** : `d0bc6ab9`, diagnostic ayant mené à `fdc92634`.

## ADR-009 — Patcher IED pour un override par proxy

- **Date** : 2026-08-20.
- **Statut** : abandonnée/rejetée.
- **Contexte** : besoin d'empêcher IED NPC Displays de créer des objets locaux sur les proxies.
- **Approche** : bridge C ABI et patch source IED 1.7.4 au niveau de la sélection de slot/custom map.
- **Raison d'abandon** : l'environnement de build IED n'est pas reproductible de façon fiable pour ce projet.
- **Conséquence** : aucun release IEDSyncTogether ne doit dépendre d'un `ImmersiveEquipmentDisplays.dll` patché.
- **Références** : branche `feature/proxy-ied-isolation`, `integration/ied-dev/*`, [IED-INTEGRATION.md](IED-INTEGRATION.md).

## ADR-010 — Ne pas utiliser `AddActorBlock` pour l'isolation sélective

- **Date** : 2026-08-20.
- **Statut** : acceptée.
- **Problème** : `AddActorBlock` bloque trop largement l'évaluation IED et les Custom Items qu'IEDSyncTogether veut lui-même créer.
- **Décision** : ne pas en faire le mécanisme d'isolation v0.10.x.
- **Conséquences** : isolation au scenegraph, pas au niveau actor block.
- **Références** : `IEDBridge::SetActorBlocked` reste historique/non central.

## ADR-011 — Isoler les NPC Displays des proxies au scenegraph

- **Date** : 2026-08-20, v0.10.0.
- **Statut** : acceptée.
- **Problème** : NPC Displays doit rester activé pour les NPC ordinaires, mais un proxy ne doit montrer que l'état distant.
- **Décision** : sur les seuls proxies suivis, inventorier les objets IED, associer les objets attendus, garder une instance autoritative et cull les autres.
- **Justification** : plugin-only, IED stock, pas de detour, pas de modification globale de NPC Displays.
- **Conséquences** : `suppressedNodes` doit être restauré au clear/remap.
- **Références** : `79ce3c46`, `963a09ce`, `src/RemoteIEDRenderer.cpp`.

## ADR-012 — Ownership partagé Helmet Toggle v0.10.2

- **Date** : 2026-08-22.
- **Statut** : acceptée, validation en jeu encore requise.
- **Décision** :
  - AnimSyncTogether possède l'animation, GPMA et OffsetGPMA ;
  - IEDSyncTogether possède le visuel Custom Item transient capturé sur `AnimObjectR/L` ;
  - IEDSyncTogether possède aussi les displays persistants comme `ExtraPelvisArmorHelmet1`.
- **Complément** : lorsque AnimSync est chargé, `AnimObjectR/L` reste exempt de l'isolation des objets parasites.
- **Justification** : éviter à la fois le doublon historique et la main vide observée avec la délégation totale.
- **Références** : `b02ea27f`, `fdc92634`, v0.10.2.

## ADR-013 — Pas de detours privés IED

- **Date** : décision issue des expérimentations antérieures ; date exacte non connue.
- **Statut** : acceptée.
- **Contexte** : des expérimentations de hooks/detours privés IED ont été associées à des crashes.
- **Décision** : privilégier les API publiques et le scenegraph CommonLibSSE-NG.
- **Réouverture** : uniquement avec une justification nouvelle, un plan de compatibilité et validation explicite.

## ADR-014 — Documentation persistante dans le dépôt

- **Date** : 2026-12-06.
- **Statut** : acceptée.
- **Problème** : le projet dépendait trop de l'historique ChatGPT/Codex.
- **Décision** : faire du dépôt la mémoire de référence via `AGENTS.md`, `docs/*` et `CHANGELOG.md`.
- **Conséquences** : toute session doit mettre à jour les documents touchés par une évolution fonctionnelle ou une connaissance durable.

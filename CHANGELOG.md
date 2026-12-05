# Changelog

Ce fichier recense uniquement les versions et changements pouvant être reconstitués de façon fiable depuis l'historique Git et la mémoire documentaire du projet. Les versions plus anciennes non suffisamment documentées ne sont pas inventées.

## Unreleased — documentation persistante

### Documentation
- Mise en place de `AGENTS.md` et de la mémoire documentaire sous `docs/`.
- Audit explicite des composants actifs, historiques et obsolètes.
- Documentation des décisions, exigences, tests, problèmes connus, conventions et procédures de passation.
- Aucun changement fonctionnel du plugin et aucun changement de version logicielle.

## 0.10.2 — 2026-08-22

### Corrections
- Restauration du rendu distant des Custom Items transients attachés à `AnimObjectR/L`.
- Correction du cas où AnimSyncTogether rejouait l'animation Helmet Toggle sur le proxy mais où la main restait vide.

### Modifications
- AnimSyncTogether reste propriétaire de l'animation/GPMA.
- IEDSyncTogether redevient propriétaire du visuel IED transient capturé.
- L'exemption d'isolation v0.10.1 pour `AnimObjectR/L` reste active.

Références : `fdc92634`, `166b5907`, `175fd35d`.

## 0.10.1 — 2026-08-21

### Corrections
- Exemption des branches `OBJECT P/R AnimObjectR` et `OBJECT P/R AnimObjectL` de l'isolation NPC Displays lorsque `AnimSyncTogether.dll` est chargé.
- Restauration d'un transient AnimSync précédemment culled par IEDSyncTogether.

Références : `b02ea27f`, `d03c5c66`.

## 0.10.0 — 2026-08-20

### Ajouts
- Isolation scenegraph spécifique aux proxies STR.
- Possibilité de conserver IED NPC Displays activé pour les NPC ordinaires.
- Suppression visuelle des objets IED non présents dans l'état distant autoritatif.
- Sélection d'une instance attendue par FormID, parent d'attache et proximité du transform.
- Restauration des objets supprimés lors du clear/remapping du proxy.

### Modifications
- Extension du watchdog à la correction de transform et à l'isolation des displays.

Références : `79ce3c46`, `963a09ce`, `3fa3319c`, `e9d1f2da`, `2c84206a`.

## 0.9.1 — 2026-08-20

### Modifications
- Première tentative d'ownership split avec AnimSyncTogether : les Custom Items `AnimObjectR/L` étaient délégués entièrement à AnimSync/OAR.

### Remplacé
- Cette règle a été remplacée en 0.10.2 après observation d'une main vide sur le proxy : AnimSync rejouait l'animation mais ne recréait pas toujours le visuel IED.

Références : `d0bc6ab9`, `5319bc37`, `fd69aaed`.

## 0.9.0 — 2026-08-20

### Ajouts
- Rendu des Custom Items IED distants.
- Watchdog persistant des transforms.
- Version public beta basée sur STRPM, mergée dans `main`.

Références : `37616c03`, `936eedbd`, `b742bd7d`, `890d98b7`, merge `ad4710a6`.

## 0.8.0 — 2026-08-20

### Modifications
- Passage au rendu de transform directement depuis les matrices brutes du scenegraph.
- Mise à jour des transforms sans exécuter les contrôleurs d'objet.

Références : `f301939e`, `d856eda9`, `ec015d5f`.

## 0.7.4 — 2026-08-20

### Corrections
- Utilisation du mode d'attache parent pour les anchors IED capturés.

Références : `0bafb2df`, `7cc76f4a`.

## 0.7.3 — 2026-08-19

### Corrections
- Correction de la reconstruction de rotation extrinsèque IED.

Références : `366067c7`, `ccdcf925`.

## 0.7.2 — 2026-08-19

### Ajouts
- Application des transforms IED capturés aux slots distants.

Références : `7df05c58`, `e93f60d5`.

## 0.7.1 — 2026-08-19

### Corrections
- Utilisation de l'anchor IED capturé pour le placement distant.

Références : `9009c8fa`, `b5917480`.

## 0.7.0 — 2026-08-19

### Ajouts
- Renderer distant des slots standards basé sur ProxyResolver.
- Durcissement de la remise de l'état distant au renderer.

Références : `796f2e9a`, `6c187f5c`, `4c93a8f6`.

## Historique antérieur

Le dépôt conserve des branches et fichiers issus d'architectures UDP/LAN et de versions antérieures à 0.7.0. Leur historique détaillé n'est pas reconstruit ici faute de preuve suffisamment complète. Voir [docs/MEMORY.md](docs/MEMORY.md) et [docs/DECISIONS.md](docs/DECISIONS.md).

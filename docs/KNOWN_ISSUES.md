# Problèmes connus

## KI-001 — Casque absent en main avec IEDSync 0.10.1

- **Statut** : correctif implémenté en 0.10.2, validation requise.
- **Gravité** : élevée pour Helmet Toggle.
- **Symptôme** : Player2 rejoue l'animation de retrait de Player1 mais la main est vide.
- **Conditions** : versions publiées IEDSyncTogether 0.10.1 + AnimSyncTogether 0.12.1 observées.
- **Attendu** : casque visible sur `AnimObjectR/L` pendant l'animation.
- **Observé** : animation correcte, aucun objet ARMOR distant en main.
- **Cause** : le décodeur IEDSync filtrant les Custom Items `AnimObjectR/L` supposait qu'AnimSync/OAR recréerait le visuel. Les logs ont montré que ce n'était pas garanti.
- **Solution tentée auparavant** : délégation totale à AnimSync depuis v0.9.1.
- **Correctif actuel** : suppression de ce filtre en v0.10.2 ; AnimSync garde l'animation, IEDSync rend le visuel.
- **Fichiers** : `src/LocalIEDState.cpp`, `src/RemoteIEDRenderer.cpp`.
- **Références** : `d0bc6ab9`, `fdc92634`.

## KI-002 — Métadonnées de version 0.3.1 obsolètes

- **Statut** : ouvert.
- **Gravité** : moyenne, confusion build/packaging.
- **Fichiers** :
  - `vcpkg.json` ;
  - `fomod/info.xml` ;
  - `fomod/ModuleConfig.xml`.
- **Attendu** : toute métadonnée active doit correspondre au statut du produit.
- **Observé** : ces fichiers annoncent 0.3.1 alors que `CMakeLists.txt` annonce 0.10.2.
- **Cause** : héritage de l'ancienne architecture.
- **Contournement** : considérer CMake comme source de vérité ; `build-vortex.ps1` lit CMake.
- **Action future** : décider si ces fichiers sont encore supportés ou doivent être archivés.

## KI-003 — Sources legacy présentes hors graphe CMake

- **Statut** : ouvert/dette technique.
- **Gravité** : moyenne pour maintenabilité, faible au runtime.
- **Fichiers** : `Config.*`, `UdpTransport.*`, `StrTransport.*`, `SyncService.*`, `ProxyResolver.*`, `StrServerDiscovery.*`.
- **Symptôme** : un nouvel agent peut croire ces classes actives.
- **Cause** : transitions successives d'architecture sans suppression.
- **Contournement** : vérifier `CMakeLists.txt` avant toute analyse.
- **Action future** : nettoyage dédié après autorisation.

## KI-004 — Documentation/piste IED patchée encore dans le dépôt

- **Statut** : ouvert, conservé historiquement.
- **Gravité** : élevée si réutilisée par erreur.
- **Fichiers** : `docs/IED-INTEGRATION.md`, `integration/ied-dev/*`.
- **Problème** : cette piste dépend d'un build IED 1.7.4 non reproductible pour le projet.
- **Attendu** : IED stock.
- **Contournement** : ne pas utiliser ces fichiers comme procédure active.
- **Décision** : ADR-009.

## KI-005 — ABI slot override historique encore exportée

- **Statut** : ouvert/dette.
- **Gravité** : faible runtime, moyenne pour compréhension.
- **Fichiers** : `include/IEDSyncTogether/Interface.h`, `src/main.cpp`.
- **Observé** : `IEDST_QuerySlotOverride` retourne toujours `kNotRemote`.
- **Cause** : vestige de la piste patch IED.
- **Risque** : un consommateur externe pourrait théoriquement dépendre de l'export ; ne pas le supprimer sans audit.

## KI-006 — Absence de tests automatisés confirmés

- **Statut** : ouvert.
- **Gravité** : moyenne.
- **Observé** : aucun framework de tests ni workflow CI de build actif dans l'arbre audité.
- **Conséquence** : validation dépend fortement de deux clients Skyrim réels et des logs.
- **Proposition** : tests unitaires des parties sérialisation/identité et CI Windows si faisable.

## KI-007 — Couverture de robustesse incomplète

- **Statut** : ouvert.
- **Gravité** : élevée avant 1.0.0.
- **Scénarios insuffisamment couverts** :
  - reconnexion ;
  - changement de cellule ;
  - save/load ;
  - mort/respawn ;
  - longue session ;
  - plus de deux joueurs.
- **Contournement** : considérer les versions actuelles comme beta/dev.

## KI-008 — État local du dépôt inconnu depuis l'audit distant

- **Statut** : information opérationnelle.
- **Gravité** : potentiellement élevée si un agent travaille sans vérifier.
- **Cause** : l'outil d'audit voit GitHub, pas le working tree du PC.
- **Règle** : exécuter `git status --short --branch` avant tout travail local.

## Problèmes historiques résolus utiles

### KI-H01 — Rotation reconstruite incorrectement
Résolu en v0.7.3 puis simplifié par l'utilisation de la matrice brute en v0.8.0. Ne pas réintroduire une conversion Euler pour le rendu final.

### KI-H02 — Mauvais mode d'attache des anchors
Résolu en v0.7.4 par utilisation du parent attachment mode pour les anchors capturés.

### KI-H03 — Re-évaluation IED réécrivant les transforms
Résolu fonctionnellement par le watchdog v0.9.0. Le watchdog reste nécessaire.

### KI-H04 — NPC Displays parasites sur les proxies
Résolu pour les tests à deux clients par l'isolation scenegraph v0.10.x, sans désactiver NPC Displays pour les NPC normaux.

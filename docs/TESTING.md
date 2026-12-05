# Stratégie de test

## Principe

IEDSyncTogether interagit avec Skyrim, SKSE, IED, STR et STRPM. La validation principale est actuellement manuelle sur deux clients réels.

**Ne jamais marquer un test comme réussi s'il n'a pas été exécuté.**

## Tests automatisés

État actuel : aucun framework de tests automatisés ni workflow CI de build actif n'a été confirmé dans l'arbre audité.

Des tests unitaires futurs sont envisageables pour les composants purs, voir [ROADMAP.md](ROADMAP.md).

## Environnement de référence

Tests historiques principaux :
- Player1 : Windows 11 ;
- Player2 : Windows 10 ;
- Skyrim SE 1.6.1170 ;
- SKSE 2.2.6 ;
- STR 1.8.0 ;
- IED 1.7.4 stock ;
- STRPM compatible ProxyResolver.

AnimSyncTogether 0.12.1 était la version publiée observée lors du dernier diagnostic Helmet Toggle.

## Pré-validation avant lancement

1. Vérifier la version dans `CMakeLists.txt`.
2. Compiler Release.
3. Vérifier le nom du ZIP.
4. Installer le même build IEDSyncTogether sur les deux clients.
5. Vérifier que les deux clients utilisent les dépendances attendues.
6. Vider/archiver les anciens logs pour faciliter la comparaison.
7. Garder NPC Displays activé pour les tests v0.10.x.

## Scénario T-001 — NPC ordinaires

But : garantir l'absence de régression globale.

Étapes :
1. lancer le jeu avant connexion STR ;
2. observer plusieurs NPC avec équipement IED ;
3. connecter ensuite les joueurs ;
4. réobserver des NPC proches.

Attendu : leurs displays IED continuent normalement. IEDSyncTogether ne doit pas parcourir/modifier les NPC ordinaires.

Résultat connu : **réussi** lors du test v0.10.x précédent.

## T-002 — Favoris/slots proxy

Étapes :
1. Player1 configure plusieurs favoris visibles ;
2. connecter Player2 ;
3. comparer visuellement le proxy ;
4. changer les favoris pendant la session.

Attendu :
- uniquement l'état distant autoritatif ;
- pas de favoris parasites issus de l'inventaire local du proxy ;
- une seule copie par display attendu.

Résultat connu : **réussi** sur la branche v0.10.x avant le correctif 0.10.2.

## T-003 — Transform watchdog

Attendu :
- `REMOTE IED WATCHDOG acquired` lors de l'acquisition ;
- correction si IED réécrit le transform ;
- après correction, deltas proches de zéro ;
- pas de trafic réseau causé par le watchdog.

Résultat historique : watchdog validé depuis v0.9.0 sur les scénarios testés.

## T-004 — Custom Item persistant Helmet Toggle

Étapes :
1. retirer le casque jusqu'à l'état ceinture ;
2. observer Player2.

Attendu :
- une seule copie à `ExtraPelvisArmorHelmet1` ;
- transform correct ;
- disparition lorsque le source n'a plus ce Custom Item.

Résultat connu : **réussi** avec v0.10.1 lors du test où le transient main échouait.

## T-005 — Helmet Toggle transient v0.10.2

**Test prioritaire, pas encore confirmé après le correctif 0.10.2.**

Préconditions :
- IEDSyncTogether 0.10.2 sur les deux clients ;
- IED stock ;
- AnimSyncTogether compatible, idéalement la version publiée actuellement utilisée ;
- NPC Displays activé.

Séquence :
1. casque sur tête Player1 ;
2. déclencher retrait ;
3. Player2 doit jouer l'animation ;
4. le visuel du casque doit apparaître en main sur `AnimObjectR/L` ;
5. fin d'animation : le transient disparaît ;
6. casque à la ceinture : une seule copie persistante ;
7. déclencher remise ;
8. même comportement transient en sens inverse ;
9. fin : aucun casque résiduel en main ou ceinture.

Logs attendus :
- AnimSync : événements GPMA/animation reçus ;
- IEDSync : `REMOTE IED CUSTOM queued` pour `AnimObjectR` ou `AnimObjectL` ;
- absence du marqueur obsolète `REMOTE IED CUSTOM delegated to AnimSync/OAR`.

Échec à surveiller :
- `REMOTE IED ISOLATION suppressed` ciblant le transient AnimObject ;
- custom reçu mais formulaire non résolu ;
- custom jamais reçu ;
- objet créé puis restant après fin de séquence.

## T-006 — Clear/remapping proxy

Étapes :
1. connecter ;
2. provoquer déconnexion/reconnexion ou remapping ;
3. observer les logs de clear ;
4. reconnecter.

Attendu :
- restauration des nodes culled par IEDSync ;
- suppression des Custom Items owned ;
- reprise propre sur le nouveau proxy.

Résultat partiel connu : restauration observée lors des tests v0.10.x. Reconnexion complète à revalider.

## T-007 — Changement de cellule

À exécuter dans les deux sens et avec displays visibles.

Attendu : remapping/rendu reprennent sans doublon ni objet stale.

Statut : couverture insuffisante.

## T-008 — Save/load

Étapes :
1. sauvegarder avec displays actifs ;
2. charger ;
3. vérifier reset et reconstruction.

Statut : couverture insuffisante.

## T-009 — Mort/respawn

Statut : non suffisamment validé.

## T-010 — Session longue

Objectif : détecter accumulation de Custom Items, nodes culled non restaurés, spam de correction, fuite ou dérive.

Statut : non suffisamment validé.

## T-011 — Plus de deux joueurs

Objectif : vérifier isolation par ConnectionID/proxy et absence de mélange des états.

Statut : non suffisamment validé.

## Tests de non-régression avant release

Minimum :
- T-001 NPC ordinaires ;
- T-002 favoris ;
- T-003 watchdog ;
- T-004 custom persistant ;
- T-005 transient Helmet Toggle si AnimSync supporté ;
- T-006 clear/remap ;
- un changement de cellule.

Pour une 1.0.0, étendre aux tests de robustesse de [ROADMAP.md](ROADMAP.md).

## Collecte de preuve

Pour chaque test important :
- noter versions exactes des plugins ;
- conserver logs Player1/Player2 ;
- noter branche/commit ;
- distinguer résultat visuel et preuve log ;
- mettre à jour [STATUS.md](STATUS.md) et [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

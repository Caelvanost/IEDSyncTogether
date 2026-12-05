# Passation

## À lire en premier

1. [../AGENTS.md](../AGENTS.md)
2. [STATUS.md](STATUS.md)
3. [MEMORY.md](MEMORY.md)
4. [ARCHITECTURE.md](ARCHITECTURE.md)
5. [DECISIONS.md](DECISIONS.md)

## Contexte essentiel

IEDSyncTogether synchronise l'état visuel IED entre joueurs STR. Le chemin actif est :
- capture IED locale ;
- sérialisation ;
- transport STRPM ;
- ProxyResolver STRPM ;
- Custom Items IED distants ;
- correction de transform + isolation scenegraph.

Le produit doit fonctionner avec **IED stock**. Ne pas reprendre la piste d'un IED patché.

## Baseline actuelle

- `main` : v0.9.0 public beta.
- `fix/helmet-toggle-ownership` : v0.9.1.
- `dev/autonomous-proxy-renderer` : v0.10.2, baseline fonctionnelle `175fd35d371a2887e3ce6a9999a826e45e9b1ce9`.
- `docs/persistent-project-memory` : restructuration documentaire basée sur cette v0.10.2.

Ne pas merger vers `main` sans validation en jeu et autorisation explicite.

## Dernier problème rencontré

Avec les versions publiées IEDSyncTogether 0.10.1 et AnimSyncTogether 0.12.1 :
- Player1 retire son casque ;
- Player2 reçoit/rejoue correctement l'animation ;
- le casque n'apparaît pas en main ;
- le casque persistant à la ceinture apparaît correctement.

Diagnostic :
- IEDSync recevait le Custom Item `OBJECT ...` attaché à `OBJECT P AnimObjectR` ;
- le décodeur le supprimait volontairement via la règle de délégation v0.9.1 ;
- AnimSync rejouait l'animation mais ne recréait pas le visuel IED ARMOR.

## Correctif implémenté

v0.10.2 :
- suppression du filtre de délégation dans `src/LocalIEDState.cpp` ;
- les transients `AnimObjectR/L` atteignent de nouveau `RemoteIEDRenderer` ;
- l'exemption d'isolation v0.10.1 reste en place dans `RemoteIEDRenderer.cpp`.

Ownership attendu :
- AnimSync = animation/GPMA ;
- IEDSync = visuel transient ;
- IEDSync = display persistant ;
- isolation = displays NPC parasites hors AnimObject.

## Prochaine action concrète

Compiler et tester v0.10.2 sur les deux clients selon T-005 de [TESTING.md](TESTING.md).

Ne pas considérer le correctif comme validé avant résultat en jeu.

Si le test échoue, collecter :
- `P1IEDSyncTogether.log` ;
- `P2IEDSyncTogether.log` ;
- logs AnimSync des deux joueurs ;
- description visuelle exacte et timing.

## Précautions

- NPC Displays doit rester activé dans le test v0.10.x.
- Ne pas installer le patch IED historique.
- Ne pas réactiver `AddActorBlock` comme solution générale.
- Ne pas utiliser `src/ProxyResolver.*` legacy à la place du ProxyResolver STRPM.
- Ne pas toucher aux modules UDP historiques pour corriger un bug du chemin STRPM.
- Ne pas convertir la matrice 3x3 vers Euler.
- Vérifier le working tree local avant toute action : l'audit distant ne voit pas les modifications locales.

## Dette à ne pas confondre avec le runtime actif

Les fichiers suivants sont historiques/obsolètes :
- `config/IEDSyncTogether.ini` ;
- `fomod/*` ;
- `integration/ied-dev/*` ;
- `docs/IED-INTEGRATION.md` ;
- plusieurs `src/*Transport/SyncService/ProxyResolver` absents du CMake.

Ils sont conservés intentionnellement jusqu'à décision de nettoyage.

## Informations potentiellement manquantes

Cette passation ne dispose pas :
- de l'état Git local de la machine utilisateur ;
- de la mémoire locale Codex ;
- de l'URL Nexus exacte ;
- de résultats de test postérieurs au correctif v0.10.2.

Un nouvel agent doit compléter ces points uniquement à partir de preuves accessibles, jamais par supposition.

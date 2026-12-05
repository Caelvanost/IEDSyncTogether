# Exigences

Les exigences distinguent comportement attendu et état d'implémentation. Leur statut de test est décrit dans [TESTING.md](TESTING.md).

## Exigences fonctionnelles

### FR-001 — Synchroniser les slots IED standards
Le joueur distant doit voir les favoris/slots IED du joueur source, pas ceux calculés localement depuis l'inventaire du proxy.

Critères :
- couvrir les 19 slots officiels exposés par IED ;
- transmettre l'identité de formulaire de façon cross-client ;
- ne pas modifier l'inventaire du proxy.

### FR-002 — Synchroniser les Custom Items visibles
Les Custom Items IED visibles capturés sur le joueur source doivent pouvoir être reproduits sur le proxy distant lorsque leur formulaire existe côté réception.

Inclut notamment les displays persistants de Helmet Toggle.

### FR-003 — Reproduire les transforms exacts
Position locale, rotation et scale distants doivent reproduire le scenegraph source.

Contrainte : la rotation autoritative est la matrice locale 3x3 brute.

### FR-004 — Utiliser l'identité proxy fournie par STRPM
La cible distante doit provenir de ProxyResolver/ConnectionID, sans heuristique de nom ou scan opportuniste.

### FR-005 — Garder NPC Displays actif pour les NPC ordinaires
L'utilisateur ne doit pas devoir désactiver IED NPC Displays globalement pour éviter les doublons sur les proxies.

Critères :
- les NPC ordinaires continuent d'afficher leurs displays IED ;
- seuls les proxies suivis sont isolés ;
- les objets proxy non autoritatifs sont masqués.

### FR-006 — Supporter Helmet Toggle avec AnimSyncTogether
Pendant une animation de retrait/remise :
- AnimSyncTogether doit pouvoir rejouer l'animation/GPMA ;
- IEDSyncTogether doit reproduire le visuel transient capturé sur `AnimObjectR/L` ;
- le visuel transient doit disparaître lorsque l'état source le retire ;
- le display persistant à la ceinture doit apparaître une seule fois lorsqu'il devient autoritatif.

### FR-007 — Nettoyer lors du remapping/reset
Quand un proxy disparaît, change ou qu'une sauvegarde est chargée :
- les objets culled par IEDSyncTogether doivent être restaurés ;
- les Custom Items appartenant à `IEDSyncTogether.esp` doivent être nettoyés ;
- l'état suivi doit être invalidé.

### FR-008 — Tolérer une indisponibilité temporaire du transport
Un changement d'état ne doit pas être perdu uniquement parce que STRPM est momentanément indisponible.

Critères :
- conserver l'état pending ;
- retry périodique ;
- heartbeat complet pour late join/recovery.

## Exigences techniques

### TR-001 — IED stock uniquement
Le produit ne doit pas exiger un `ImmersiveEquipmentDisplays.dll` modifié ou recompilé.

### TR-002 — Interfaces publiques
Utiliser les API publiques d'IED, SKSE/CommonLibSSE-NG et STRPM. Toute dépendance à une API privée doit faire l'objet d'une nouvelle décision explicite.

### TR-003 — Aucune mutation d'inventaire pour le rendu
IEDSyncTogether ne doit ni ajouter, retirer, équiper ni déséquiper un objet du proxy pour obtenir un display.

### TR-004 — Identité de formulaire portable
Le wire format doit utiliser `plugin + local FormID`, pas un FormID runtime complet supposé identique entre clients.

### TR-005 — Exécution scenegraph sur game thread
Les lectures/modifications d'objets Skyrim/scenegraph déclenchées depuis des callbacks réseau doivent être relayées vers la task queue SKSE lorsque nécessaire.

### TR-006 — Logs diagnostiques
Les erreurs de transport, mapping, formulaire non résolu, rendu, watchdog et isolation doivent être observables dans `IEDSyncTogether.log`.

### TR-007 — Pas de réseau UDP IEDSyncTogether dans le chemin actif
Le chemin v0.10.x utilise STRPM. Le code UDP historique ne doit pas redevenir une dépendance implicite.

## Compatibilité

### CR-001 — Environnement de référence
Combinaison connue du projet :
- Skyrim SE 1.6.1170 ;
- SKSE 2.2.6 ;
- STR 1.8.0 ;
- IED 1.7.4 stock ;
- STRPM v0.8.2+ compatible ProxyResolver.

### CR-002 — AnimSync
Helmet Toggle/GPMA est testé conjointement avec AnimSyncTogether. La version publiée observée lors du dernier diagnostic était 0.12.1.

### CR-003 — Load order
Les formulaires synchronisés ne peuvent être résolus que si le plugin correspondant existe sur le client receveur. Une absence de formulaire doit être loggée et l'objet ignoré plutôt que remplacé arbitrairement.

## Performance

### PR-001 — Capture bornée
La capture locale actuelle est cadencée à 400 ms et ne doit pas devenir une boucle non bornée.

### PR-002 — Watchdog local sans trafic réseau
Le watchdog à 100 ms ne doit pas émettre de trafic simplement pour corriger un transform.

### PR-003 — Isolation ciblée
Le traversal d'isolation doit rester limité aux proxies suivis, pas à l'ensemble des NPC chargés.

## Comportements explicitement refusés

### RR-001
Exiger de désactiver globalement NPC Displays comme solution finale.

### RR-002
Patcher/recompiler IED comme dépendance de release.

### RR-003
Résoudre les proxies par nom, scan `ProcessLists` ou heuristique similaire.

### RR-004
Revenir à la conversion Euler comme source de vérité pour le transform final.

### RR-005
Réactiver l'ancien UDP/LAN comme chemin par défaut sans décision nouvelle.

## Critères d'acceptation avant promotion de v0.10.x

- build Release réussi sur l'environnement Windows du projet ;
- scénario Helmet Toggle 0.10.2 réussi sur les deux directions ;
- favoris standards et Custom Items persistants sans doublon ;
- NPC ordinaires inchangés avec NPC Displays activé ;
- proxy limité à l'état distant attendu ;
- reconnect/cell/save-load suffisamment vérifiés pour le niveau de release visé ;
- aucun crash attribuable au renderer/watchdog ;
- logs des deux clients cohérents ;
- documentation et changelog à jour.

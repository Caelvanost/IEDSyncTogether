# État actuel du projet

**Date de cette photographie documentaire : 2026-12-06.**

## Version et branches

- Version du code de développement : **0.10.2** dans `CMakeLists.txt`.
- Baseline fonctionnelle auditée : `dev/autonomous-proxy-renderer` @ `175fd35d371a2887e3ce6a9999a826e45e9b1ce9`.
- Branche créée pour la restructuration documentaire : `docs/persistent-project-memory`.
- `main` : v0.9.0 public beta, HEAD historique `ad4710a6b33b966af55d8a0326f1dae0e27460ed`.
- `fix/helmet-toggle-ownership` : base v0.9.1.
- `feature/proxy-ied-isolation` : expérimentation patch IED abandonnée, ne pas merger.

La branche v0.10.2 est 14 commits devant `main` et 11 commits devant `fix/helmet-toggle-ownership` au moment de l'audit.

## Dernières modifications significatives

### v0.10.0
Isolation scenegraph des displays IED parasites sur les proxies, sans désactiver NPC Displays globalement.

### v0.10.1
Exemption `AnimObjectR/L` de l'isolation lorsque AnimSyncTogether est chargé.

### v0.10.2
Retrait du filtre qui déléguait entièrement le visuel `AnimObjectR/L` à AnimSync. IEDSyncTogether recrée désormais le Custom Item transient, tandis qu'AnimSync garde l'animation.

## Fonctionnalités opérationnelles avec preuve de test

Validées dans les essais précédents à deux clients :
- transport STRPM et résolution de proxy ;
- favoris/slots standards distants ;
- transforms exacts maintenus par watchdog ;
- Custom Item persistant de casque à la ceinture ;
- NPC Displays activé pour les NPC ordinaires ;
- isolation des objets NPC Displays parasites sur les proxies ;
- restauration des objets culled lors du clear proxy.

## Fonctionnalités implémentées mais à vérifier

### Correctif 0.10.2 Helmet Toggle

Implémenté dans `fdc92634`, versionné en `166b5907`, documenté en `175fd35d`.

Le test qui a motivé le correctif utilisait les versions publiées :
- IEDSyncTogether 0.10.1 ;
- AnimSyncTogether 0.12.1.

Symptôme alors observé : Player2 jouait correctement l'animation de retrait de Player1, mais le casque n'apparaissait pas en main. Les logs montraient que le Custom Item était filtré côté IEDSync et qu'AnimSync ne créait pas le visuel ARMOR.

**La 0.10.2 n'a pas encore été confirmée en jeu après ce changement dans l'historique disponible.**

## Travaux en cours

1. Restructuration documentaire et mémoire persistante.
2. Validation en jeu de la 0.10.2.
3. Décision future sur la promotion v0.10.x vers `main`.

## Blocages actuels

Aucun blocage de conception identifié.

Blocage de validation : le build/test Skyrim doit être exécuté sur un poste Windows disposant de l'environnement du projet.

## État des tests

- Tests automatisés : aucun framework/suite confirmé dans le dépôt.
- CI active : aucune CI de build courante observée sur la branche auditée.
- Tests manuels : principaux résultats consignés dans [TESTING.md](TESTING.md).
- Build de la restructuration documentaire : non applicable au code ; aucun C++ modifié.
- Build v0.10.2 dans cette session documentaire : non exécuté.

## Modifications locales non enregistrées

**Inconnues.** L'audit a accès au dépôt GitHub distant mais pas au working tree local du PC utilisateur. Un nouvel agent doit obligatoirement exécuter :

```powershell
git status --short --branch
git diff
git diff --staged
```

avant toute modification locale.

## Contradictions/dettes visibles

- `vcpkg.json` annonce `version-string: 0.3.1` alors que CMake annonce 0.10.2.
- `fomod/info.xml` et `fomod/ModuleConfig.xml` annoncent 0.3.1 et décrivent l'ancien transport.
- `config/IEDSyncTogether.ini` décrit l'ancien pipeline configurable/UDP et n'est pas utilisé par le build actif.
- [IED-INTEGRATION.md](IED-INTEGRATION.md) et `integration/ied-dev/*` décrivent une piste patch IED abandonnée.
- plusieurs sources historiques sont encore dans `src/` sans être compilées.
- l'ABI `IEDST_QuerySlotOverride` reste exportée mais retourne systématiquement `kNotRemote`.

Voir [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

## Prochaine action recommandée

Compiler et installer v0.10.2 sur les deux clients, avec IED stock et AnimSyncTogether, puis exécuter le scénario Helmet Toggle complet de [TESTING.md](TESTING.md). Ne pas merger vers `main` avant résultat concluant.

# Conventions de développement

## Langue

- Documentation projet : français.
- Identifiants C++, API, noms de branches, logs et termes techniques : conserver leur forme originale.
- Logs runtime existants : anglais ; rester cohérent avec le code actuel.

## C++

- Standard : C++23.
- Namespace principal : `IEDSyncTogether`.
- Précompilé : `src/PCH.h`.
- Préférer RAII, `std::jthread`, `std::stop_token`, `std::scoped_lock`, conteneurs STL.
- Éviter les accès Skyrim hors game thread lorsqu'ils proviennent de threads réseau/timers.
- Ne pas introduire d'ownership C++ partagé à travers une frontière DLL C ABI.
- Préférer des structures sérialisables simples et des identités stables.

## Organisation

Le code actif doit rester lisible depuis `CMakeLists.txt`. Un fichier présent sous `src/` mais non compilé doit être considéré comme historique tant qu'une décision ne le réactive pas.

Responsabilités actuelles :
- `FormIdentity` : identité cross-client ;
- `IEDBridge` : accès IED public pour capture ;
- `LocalIEDState` : modèle/wire ;
- `LocalCaptureProbe` : capture ;
- `STRPMAdapter` : transport + ProxyResolver ;
- `RemoteIEDRenderer` : rendu, watchdog, isolation ;
- `main.cpp` : lifecycle SKSE.

## Nommage

Suivre le style existant :
- classes/types : PascalCase ;
- fonctions/méthodes : PascalCase pour l'API de classes existante, helpers locaux selon style du fichier ;
- membres privés : préfixe `_` ;
- constantes locales : `kName` ;
- enum values : `kValue`.

Ne pas reformater massivement un fichier sans lien avec la tâche.

## Scenegraph et transforms

- Capturer/appliquer la matrice locale brute 3x3.
- Ne pas convertir vers Euler pour le rendu final.
- Les corrections doivent cibler l'objet IED attendu, identifié par FormID + attachment et matching de transform.
- Toute opération de culling doit être réversible et limitée aux proxies suivis.

## Gestion des erreurs

- Une dépendance indisponible doit produire un log explicite et un comportement dégradé sûr.
- Un formulaire distant non résolu doit être ignoré/loggé ; ne pas choisir arbitrairement un autre objet.
- Éviter les exceptions à travers callbacks SKSE/STRPM.
- Ne pas masquer les échecs de dispatch Papyrus.

## Journalisation

Utiliser `SKSE::log`/spdlog.
- `info` : lifecycle, mapping, premier événement significatif ;
- `warn` : dépendance manquante, formulaire non résolu, transport défaillant ;
- `trace/debug` : répétitions fréquentes ou détails à fort volume.
Éviter de spammer une même erreur à chaque tick si son état n'a pas changé.

## Versionnement

Source de vérité : `CMakeLists.txt::project(VERSION ...)`.

Consigne permanente :
- patch (`x.y.Z`) : bugfix ou feature mineure ;
- minor (`x.Y.0`) : changement structurel fonctionnel conséquent ;
- documentation seule : pas de bump logiciel sauf si elle accompagne une release.

Les scripts de packaging doivent dériver la version de CMake plutôt que dupliquer une valeur.

## Git

- Travail fonctionnel sur branche dédiée.
- Ne pas force-push.
- Ne pas réécrire l'historique partagé.
- Préserver les modifications locales détectées.
- Ne pas supprimer une branche historique sans autorisation.
- Ne pas merger vers `main` ni publier une release sans autorisation explicite.
- La consigne permanente du projet demande de publier les changements de développement sur le repo correspondant ; utiliser des commits explicites et non destructifs.

Messages de commit : impératifs et ciblés, par exemple :
- `Fix AnimObject transient rendering`
- `Document proxy isolation architecture`

## Documentation

Toute évolution comportementale doit mettre à jour au minimum :
- `STATUS.md` ;
- `HANDOVER.md` ;
- document technique concerné ;
- `CHANGELOG.md` si significatif.

Toute décision durable → `DECISIONS.md`.
Tout enseignement non évident → `MEMORY.md`.
Tout bug utile à la non-régression → `KNOWN_ISSUES.md`.

## Secrets et fichiers locaux

Ne jamais committer :
- tokens GitHub/Nexus/OpenAI ;
- fichiers d'authentification ChatGPT/Codex ;
- `.env` locaux contenant des secrets ;
- clés/certificats privés ;
- contenu du dossier `.codex` copié aveuglément.

Voir `.gitignore`.

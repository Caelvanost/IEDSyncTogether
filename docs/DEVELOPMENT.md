# Guide de développement

## Environnement connu

Le projet est développé principalement sous Windows.

Environnement utilisateur connu :
- Visual Studio 18 2026 ;
- MSVC 14.51 ;
- CMake ;
- vcpkg ;
- CommonLibSSE-NG ;
- Skyrim SE 1.6.1170 ;
- SKSE 2.2.6 ;
- STR 1.8.0 ;
- IED 1.7.4 stock ;
- Vortex.

Ces versions décrivent l'environnement de travail observé. Si un autre environnement est utilisé, consigner le résultat réel dans [STATUS.md](STATUS.md).

## Prérequis

- Git ;
- CMake >= 3.24 ;
- compilateur compatible C++23 ;
- vcpkg ;
- port `commonlibsse-ng` disponible via le registre Colorglass configuré dans `vcpkg-configuration.json`.

`vcpkg.json` ne liste que `commonlibsse-ng`. Sa valeur `version-string: 0.3.1` est une métadonnée obsolète, voir [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

## Clonage et reprise

```powershell
git clone https://github.com/Caelvanost/IEDSyncTogether.git
cd IEDSyncTogether
git fetch --all --prune
git status --short --branch
```

Avant de choisir une branche, lire [STATUS.md](STATUS.md) et [HANDOVER.md](HANDOVER.md).

Pour reprendre le développement v0.10.x :

```powershell
git switch dev/autonomous-proxy-renderer
git pull --ff-only
```

Ne pas écraser des modifications locales.

## vcpkg

Le script `build-vortex.ps1` cherche :
1. `$env:VCPKG_ROOT` ;
2. sinon `C:\dev\vcpkg`.

Toolchain attendu :

```text
<VCPKG_ROOT>\scripts\buildsystems\vcpkg.cmake
```

Le registre CommonLibSSE-NG est défini dans `vcpkg-configuration.json`.

## Build manuel via script

Commande recommandée :

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build-vortex.ps1
```

Ou avec racine explicite :

```powershell
.\build-vortex.ps1 -VcpkgRoot "C:\dev\vcpkg" -Configuration Release
```

Le script :
1. lit la version dans `CMakeLists.txt` ;
2. configure `build/` ;
3. applique un petit correctif au fichier C++ généré par CommonLibSSE si nécessaire pour les string literals ;
4. compile ;
5. localise `IEDSyncTogether.dll` ;
6. génère `Data/IEDSyncTogether.esp` minimal ;
7. crée le package sous `build/package` ;
8. écrit `dist/IEDSyncTogether-vX.Y.Z.zip`.

## Build CMake direct

Pour diagnostiquer :

```powershell
cmake -S . -B build "-DCMAKE_TOOLCHAIN_FILE=$env:VCPKG_ROOT\scripts\buildsystems\vcpkg.cmake"
cmake --build build --config Release
```

Le build direct ne réalise pas nécessairement le packaging final.

## Installation de test

Déployer sur les deux clients :
- `IEDSyncTogether.dll` sous `Data/SKSE/Plugins` ;
- `IEDSyncTogether.esp` sous `Data`.

Installer également les dépendances runtime compatibles sur les deux machines.

Pour v0.10.x :
- garder IED 1.7.4 stock ;
- garder IED NPC Displays activé ;
- ne pas installer de DLL IED patché issu de `integration/ied-dev`.

## Debug

Journal :

```text
Documents\My Games\Skyrim Special Edition\SKSE\IEDSyncTogether.log
```

Pour un bug multiplayer, collecter idéalement les logs des deux clients sur la même session.

Marqueurs de base :

```text
IEDSyncTogether v...
STRPM adapter started
STRPM ProxyResolver listener registered
LOCAL IED ...
REMOTE IED SLOT queued
REMOTE IED CUSTOM queued
REMOTE IED WATCHDOG ...
REMOTE IED ISOLATION ...
```

## Particularités threading

- `LocalCaptureProbe` possède un timer mais programme le travail Skyrim via `SKSE::GetTaskInterface()`.
- les callbacks STRPM doivent transmettre l'application au game thread ;
- le watchdog possède un thread de cadence et programme les ticks via la task queue.

Lors d'un debug de crash, vérifier d'abord qu'aucun accès `RE::Actor` / scenegraph n'a été ajouté directement depuis un callback/thread de transport.

## Dépendances externes

### IED
API utilisée par nom Papyrus (`IED`) :
- `GetSlottedForm` ;
- création/configuration/suppression de Custom Items ;
- `Evaluate`.

### STRPM
Chargé dynamiquement. L'en-tête vendored est `include/STRPluginMessagingAPI/STRPluginMessagingAPI.h`.

### AnimSyncTogether
Pas une dépendance obligatoire pour le cœur IEDSync, mais interaction importante pour Helmet Toggle. Détection runtime via `GetModuleHandleW(L"AnimSyncTogether.dll")`.

## Fichiers historiques à ne pas prendre comme instructions actives

- `config/IEDSyncTogether.ini` ;
- `fomod/*` ;
- `optional/RelayHost/*` ;
- `integration/ied-dev/*` ;
- [IED-INTEGRATION.md](IED-INTEGRATION.md) ;
- modules C++ legacy non présents dans CMake.

Ils sont documentés dans [ARCHITECTURE.md](ARCHITECTURE.md) et [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

## CI et tests automatisés

Aucune CI de build active ni suite de tests automatisés n'a été confirmée pendant l'audit. Ne pas supposer qu'un push déclenche une validation. Voir [TESTING.md](TESTING.md).

## Secrets

Le dépôt ne doit contenir aucun secret. Utiliser des variables d'environnement/local config hors Git pour tout token futur.

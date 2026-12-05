# IED slot-override integration — ARCHIVE HISTORIQUE

> **Statut : ABANDONNÉ / NON ACTIF.**
>
> Ce document décrit une tentative historique de patch d'Immersive Equipment Displays 1.7.4. Elle ne fait **pas** partie de l'architecture v0.10.x. Le projet ne dispose pas d'un environnement suffisamment reproductible pour reconstruire IED de façon fiable ; les releases IEDSyncTogether doivent utiliser **IED stock**. Ne pas appliquer ce patch comme procédure de développement actuelle.
>
> Source de vérité actuelle : [ARCHITECTURE.md](ARCHITECTURE.md), [DECISIONS.md](DECISIONS.md#adr-009--patcher-ied-pour-un-override-par-proxy) et [STATUS.md](STATUS.md).

Le contenu ci-dessous est conservé sans suppression pour comprendre l'expérimentation et éviter de la répéter sans nouvelle justification.

---

IEDSyncTogether avait exploré une petite ABI C permettant à IED de demander si un slot d'un proxy distant devait être vide ou utiliser un formulaire spécifique déjà présent.

L'API historique était `IEDST_QuerySlotOverride(actorFormID, slotIndex, outFormID)` avec :
- `0` : acteur non distant ;
- `1` : slot autoritatif vide ;
- `2` : formulaire autoritatif.

Le patch expérimental associé est conservé sous `integration/ied-dev/ied-sync-together.patch` et le bridge sous `integration/ied-dev/IEDSyncTogetherBridge.h`.

## Pourquoi cette piste a été abandonnée

IED 1.7.4 expose publiquement la lecture des slots mais pas d'override par acteur correspondant au besoin. Un patch source pouvait techniquement ajouter ce point d'extension, mais la chaîne de build IED n'est pas reproductible de façon suffisamment fiable dans ce projet.

Une release dépendant d'un DLL IED recompilé serait donc fragile et non maintenable.

## Architecture qui l'a remplacée

La branche v0.10.x :
- utilise IED stock ;
- crée les displays autoritatifs via l'API Papyrus Custom Item ;
- isole les displays parasites des proxies directement au scenegraph ;
- laisse les NPC ordinaires fonctionner normalement.

## Autres éléments historiques liés

`include/IEDSyncTogether/Interface.h` et l'export `IEDST_QuerySlotOverride` existent encore. Dans v0.10.2, l'export retourne `kNotRemote` et n'est pas le mécanisme actif. Leur suppression éventuelle doit faire l'objet d'un audit de compatibilité.

## Ancien contexte transport

Les premières versions associées à cette intégration décrivaient aussi `Transport=STR`, un fallback UDP et un INI. Ces éléments appartiennent à l'ancienne architecture `Config/StrTransport/UdpTransport/SyncService`, aujourd'hui hors du graphe CMake actif.

Voir [KNOWN_ISSUES.md](KNOWN_ISSUES.md) pour les fichiers obsolètes encore présents.

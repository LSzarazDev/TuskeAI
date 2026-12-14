# TuskeAI Roadmap

Utoljára frissítve: 2026-12-14, a repo tényleges állapota alapján.

## Első kör
- [x] Xcode projekt feltöltése — a `TuskeAI.xcodeproj` a repóban van, iOS és macOS destinationnel
- [x] Ollama kapcsolat stabilizálása — a `ModelService` Ollama és OpenAI-kompatibilis endpointot is kezel, hibakezeléssel
- [x] iPhone kliens teszt — működő iPhone build készült, az asszisztens magja stabilizálva
- [ ] Mac kliens teszt — a macOS destination és a platformfüggő kód megvan, az éles Mac-teszt még hátravan
- [x] Tailscale távoli elérés ellenőrzése — az Ollama preset endpointok Tailscale címen keresztül érik el a modellt

## Később
- [ ] Magyar hangfelismerés — a mikrofon- és beszédfelismerés-engedély kezelése megvan, maga a felismerés még nincs bekötve
- [x] Magyar beszédhang — `VoiceManager`, hu-HU hanggal, a válaszokat fel is olvassa
- [ ] Kamera / látás funkció
- [ ] Műhely mód — a belépő felület („Belépek a Műhelybe") megvan, a külön műhelyfunkciók még hátravannak
- [x] Több AI modell kezelése — modellpresetek (OpenAI + több Ollama modell), egyedi endpoint, modellnév és személyiség profilonként

## Ami már megvan, bár a régi roadmapben nem szerepelt
- [x] PermissionEngine — mikrofon, beszédfelismerés, helyi hálózat, naptár, emlékeztetők és névjegyek engedélykezelése
- [x] Apple Sign In kezelés, iOS-en és macOS-en is
- [x] iCloud profilszinkron (CloudKit) a modellprofilokhoz
- [x] Agent-/modellprofil-választó személyiséggel
- [x] Webes forrás a repóban (`TuskeAI-Web`)

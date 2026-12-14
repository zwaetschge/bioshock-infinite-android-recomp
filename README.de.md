# BioShock Infinite — Android Static-Recomp- & Lazy-JIT-Port

> **English version:** [README.md](README.md)

Ein inoffizieller, zu 100 % sauberer (Clean-Room) Android-(`arm64-v8a`)-Recompilations- und Kompatibilitäts-Port für die Windows-PC-Version (Win32, Unreal Engine 3 / Direct3D 11) von **BioShock Infinite**.

**Dieses Repository enthält keinerlei urheberrechtlich geschützte Spieldateien, Binaries, Assets oder gelifteten Spielcode.** Du benötigst deine eigene, legal erworbene Windows-PC-Kopie von *BioShock Infinite*.

---

## Dual-Mode-Architektur (Lazy-JIT + Self-Build AOT)

| Modus | Bereitstellung | Ideal für | Clean-Room? |
|---|---|---|---|
| **Vorgebaute Lazy-JIT-APK** (`BioShockInfinite-Android-*-lazy.apk`) | Download aus Releases oder Bau mit `./build.sh --lazy` | Schnellster Einstieg; übersetzt x86-32-Funktionen bei Bedarf per Cranelift nach ARM64 und speichert sie dauerhaft auf dem Gerät (`jit-cache/`) | **100 % Clean-Room** (`0` geliftete Symbole, `0` Spieldateien) |
| **Self-Build AOT-APK** (`BioShockInfinite-Android-*-aot.apk`) | Lokal aus deiner eigenen PC-Installation bauen mit `./build.sh /pfad/zu/BioShockInfinite` | Maximale CPU-Leistung & minimale Nachlade-Ruckler; kompiliert alle 6 Win32-PE-Module (`BioShockInfinite.exe`, `binkw32.dll`, `PhysX3_x86.dll`, `ApexFrameworkSHIPPING_x86.dll`, `APEX_ClothingSHIPPING_x86.dll`, `nvtt.dll`) offline nach ARM64 (`121.194` Funktionen in ~8 s über `bsi-aot`) mit automatischem Lazy-JIT-Fallback | Lokal von dir gebaut (nicht weiterverbreiten) |

---

## Hauptfunktionen

- **Grafik (Direct3D 11 + DXGI → Vulkan)**: Eigene 32-Bit-Guest-COM-Bridge über DXVK Native 1.9.2b (`d3d11.floatControls = False`, `d3d11.invariantPosition = True`, persistenter `DXVK_STATE_CACHE_PATH`, 3D-Textur-Staging, 10 Context-Getter).
- **Dynamisches Display & Seitenverhältnisse (4:3 / 16:10 / 31:27 / 16:9 / Ultrawide)**:
  - Kein festes 16:9 — skaliert `Nativ / 1080p / 900p / 720p / 540p` dynamisch auf das gewählte Seitenverhältnis (`Auto (Gerät) | 4:3 | 16:10 | 16:9 | Strecken`) inkl. voller 4:3-, 3:2-, 16:10- und 16:9-Modus-Enumeration in DXGI/D3D9/Win32.
  - Verzerrungsfreies zentriertes Letterbox/Pillarbox auf schwarzem Hintergrund bei abweichendem Display-Format (ausser `Strecken`) inkl. 1:1-Touch-Mapping auf die aktive Spielfläche.
- **On-Demand-Vulkan-Treiber (kein gebündeltes Turnip)**:
  - Keine Mesa-Turnip-Binary in `jniLibs/` eingebettet.
  - **Qualcomm Adreno 6xx/7xx/8xx**: 1-Klick-Downloader/Updater im Launcher lädt das aktuelle `DD-Turnip-Emu` (SHA-256-geprüft) von [Droid-Deck/Drivers](https://github.com/Droid-Deck/Drivers).
  - **Eigener Vulkan-Treiber**: Import beliebiger Adrenotools-`.zip`-Pakete (`meta.json` + `.so`) oder `.so`-Dateien über Android SAF.
  - **Mali / Immortalis / Xclipse**: Nutzen automatisch den System-Vulkan-Treiber.
  - **Sicherheit**: SELinux-sicherer Vulkan-Vorab-Probe, `PT_LOAD`-Seitengrössenprüfung (`4 KiB` vs. `16 KiB`) und `.vk_boot_pending`-Crash-Guard mit automatischem Fallback auf System.
- **Audio**: Multi-Instanz-XAudio2.7 (Wwise + Bink) und DirectSound-8-Mixer über natives Android AAudio (`48 kHz` Stereo).
- **Steuerung & Gyro-Zielen**:
  - Volle USB-/Bluetooth-Gamepad-Unterstützung (XInput) + Touch-Overlay (blendet sich bei physischem Controller automatisch aus, reicht Menü-Tipps durch, Phantom-Gamepad-Filter).
  - **Integriertes Gyro-Zielen** (`Sensor.TYPE_GYROSCOPE`): Standardmässig Aus; im Launcher konfigurierbar (`Aus`, `Beim Zielen (L2/LT)`, `Immer an`), Empfindlichkeit (`0.5×`–`2.0×`) und Y-Achse invertieren; ausrichtungsbewusst (`ROTATION_90`/`ROTATION_270`) mit sauberem `onPause()`-Unregister.
- **Zweisprachiger Launcher (DE + EN)**: Folgt automatisch der Android-Systemsprache mit manueller Umschaltung.
- **3-Wege-Spielimport & zugängliche Spielstände**:
  - Import per Android-SAF-Ordnerauswahl, ZIP/ZIP64-Auswahl oder automatischer SD-Karten-/Speicherauswahl (`getExternalFilesDirs`).
  - Prüft Pflichtdateien (`Binaries/Win32/BioShockInfinite.exe`, `XGame/CookedPCConsole_FR`, `Engine/Config`; optional `DLC/`).
  - Spielstände liegen direkt zugänglich unter `Android/media/ch.plum.bioshockinfiniterecomp/saves/` (mit `.nomedia`).
- **Diagnose & Lebenszyklus**:
  - 1-Klick **Log kopieren** und **Log für GitHub exportieren** (SAF `.txt`) inkl. Diagnose-Header (Gerät, GPU, aktiver Vulkan-Treiber & Version, Auflösung, Preset, APK-/JIT-Version).
  - Sauberer Neustart beim Beenden oder Wegwischen aus Recents (`GameTaskService`) ohne „Beenden erzwingen“.
- **Android 15+ bereit**: `arm64-v8a`, `minSdk 29`, `targetSdk 35`, `16-KiB`-ELF- & APK-Ausrichtung (`zipalign -c -P 16 4`), `android:extractNativeLibs="false"`, APK-Signatur v2+v3 (`--v4-signing-enabled false`).

---

## Schnellstart (Lazy-JIT-APK)

1. `BioShockInfinite-Android-0.1.1-lazy.apk` auf einem `arm64-v8a`-Gerät (Android 10+) installieren.
2. Launcher öffnen und den PC-Ordner von *BioShock Infinite* (mit `Binaries/Win32/BioShockInfinite.exe`, `XGame/`, `Engine/`, optional `DLC/`) über **Ordner wählen** oder **ZIP wählen** importieren.
3. *(Optional, Qualcomm Adreno 6xx/7xx/8xx)* Unter **Einstellungen → Vulkan-Treiber → DD-Turnip laden** den aktuellen Turnip-Treiber laden.
4. **Spielen** antippen.

---

## Aus dem Quellcode bauen (Docker / Reproduzierbar)

### 1. Clean-Room Lazy-JIT-APK (ohne Spieldateien)

```bash
./build.sh --lazy
# Ausgabe: out/BioShockInfinite-Android-0.1.1-lazy.apk + out/SHA256SUMS.txt
```

### 2. Self-Build AOT-APK (maximale CPU-Leistung)

Pfad zur eigenen, legal erworbenen PC-Installation von *BioShock Infinite* übergeben (nur lesender Zugriff):

```bash
./build.sh "/pfad/zu/BioShock Infinite"
# Kompiliert alle 6 Win32-Module per bsi-aot nach ARM64 und erzeugt:
#   out/BioShockInfinite-Android-0.1.1-aot.apk + out/SHA256SUMS.txt
```

---

## Aktueller Verifikationsstatus

Siehe [port/RECOMP_STATUS.md](port/RECOMP_STATUS.md) für den detaillierten Stand der Host-Verifikation (Lavapipe + Xvfb), der Offline-AOT-Metriken, der Packaging-/ISA-/Clean-Tree-Gates sowie der Hardware-Verifikation.

## Rechtliches

Siehe [LICENSE](LICENSE) und [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

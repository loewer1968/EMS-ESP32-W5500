# Architektur- und Implementierungsplan: W5500 SPI-Ethernet-Unterstützung für EMS-ESP32

## 1. Übersicht und Zielsetzung

Dieses Dokument beschreibt das technische Konzept und den detaillierten Implementierungsplan zur Erweiterung von **EMS-ESP32** um native Unterstützung für den **WIZnet W5500 SPI-Ethernet-Controller**.

Bisher unterstützte EMS-ESP32 ausschließlich RMII-basierte Ethernet-PHYs (LAN8720, TLK110, RTL8201) über die interne EMAC-Peripherie des klassischen ESP32. Die Integration des W5500 ermöglicht:
1. **Ethernet auf Boards mit PSRAM ohne Clock-Konflikte**: Der RMII-Takt auf GPIO16/17 kollidiert auf klassischen ESP32-WROVER-Boards mit dem internen PSRAM. Der W5500 nutzt Standard-SPI und hat keinerlei Takteinschränkungen bezüglich PSRAM.
2. **Ethernet auf ESP32-S3 und ESP32-C3**: Diese modernere Chipgeneration besitzt keine interne RMII-EMAC, unterstützt jedoch SPI-Ethernet uneingeschränkt.
3. **Flexible Pinbelegung**: SPI-Pins (CS, SCK, MISO, MOSI) sowie optionale Steuerleitungen (INT/IRQ, RST) können flexibel über die GPIO-Matrix gemappt werden.

---

## 2. Technische Grundlagen & Treiber-Architektur

### 2.1 Framework- und SDK-Treiberstatus
* **Framework**: Arduino ESP32 Core 3.3.12 auf Basis von ESP-IDF 5.5.5 (`esp32-arduino-lib-builder`).
* **Kompilierte Treiber**: In `libesp_eth.a` sind die W5500-Objektdateien (`esp_eth_mac_w5500.c.obj` und `esp_eth_phy_w5500.c.obj`) bereits vollständig enthalten.
* **SDK-Konfiguration**: `CONFIG_ETH_USE_SPI_ETHERNET=1` und `CONFIG_ETH_SPI_ETHERNET_W5500=1` sind in den `sdkconfig.h`-Dateien der SDK-Bibliotheken bereits aktiviert.
* **Arduino ETH-Bibliothek**: `ETHClass` (`libraries/Ethernet/src/ETH.h` und `ETH.cpp`) stellt die Überladung für SPI-Ethernet bereit:
  ```cpp
  bool begin(
      eth_phy_type_t type,
      int32_t phy_addr,
      int cs,
      int irq,
      int rst,
      spi_host_device_t spi_host,
      int sck = -1,
      int miso = -1,
      int mosi = -1,
      uint8_t spi_freq_mhz = ETH_PHY_SPI_FREQ_MHZ
  );
  ```
* **Interrupt vs. Polling**:
  - Wenn ein Interrupt-Pin angegeben wird (`irq >= 0`), nutzt der W5500-Treiber GPIO-Interrupts.
  - Wenn kein Interrupt-Pin angeschlossen ist (`irq = -1`), kann vor `ETH.begin()` über `ETH.setPollPeriod(ms)` ein Polling-Intervall (z. B. 10 ms) konfiguriert werden.
* **Netzwerk-Stack & Events**:
  - Der Treiber bindet den W5500 nahtlos in `esp-netif` und `lwIP` ein.
  - Alle System-Events (`ETHERNET_EVENT_START`, `ETHERNET_EVENT_CONNECTED`, `ETHERNET_EVENT_GOT_IP`, `ETHERNET_EVENT_DISCONNECTED`, etc.) und Services (DHCP, statische IP, IPv6, mDNS) verhalten sich für die Anwendungslogik von EMS-ESP identisch zu RMII-Ethernet.

---

## 3. Erforderliche Änderungen im Code

### 3.1 PHY-Typ-Definition
* **Datei**: `src/core/system.h`
* **Änderung**: Erweiterung des Enums `PHY_type`:
  ```cpp
  enum PHY_type : uint8_t {
      PHY_TYPE_NONE    = 0,
      PHY_TYPE_LAN8720 = 1,
      PHY_TYPE_TLK110  = 2,
      PHY_TYPE_RTL8201 = 3,
      PHY_TYPE_W5500   = 4
  };
  ```

### 3.2 Einstellungen (WebSettings & Persistenz)
* **Datei**: `src/web/WebSettingsService.h`
* **Änderung**: Ergänzung der SPI-Ethernet-Konfigurationsfelder in `WebSettings`:
  ```cpp
  int8_t  eth_cs;       // W5500 Chip Select GPIO (-1 = nicht konfiguriert)
  int8_t  eth_irq;      // W5500 Interrupt GPIO (-1 = Polling-Modus)
  int8_t  eth_rst;      // W5500 Hardware-Reset GPIO (-1 = nicht verwendet)
  int8_t  eth_sck;      // SPI SCK GPIO (-1 = Default SPI Host Pin)
  int8_t  eth_miso;     // SPI MISO GPIO (-1 = Default SPI Host Pin)
  int8_t  eth_mosi;     // SPI MOSI GPIO (-1 = Default SPI Host Pin)
  uint8_t eth_spi_host; // 0 = SPI2_HOST (HSPI / FSPI), 1 = SPI3_HOST (VSPI)
  ```
* **Datei**: `src/core/default_settings.h`
* **Änderung**: Definition von Standardwerten:
  ```cpp
  #ifndef EMSESP_DEFAULT_ETH_CS
  #define EMSESP_DEFAULT_ETH_CS 5
  #endif
  #ifndef EMSESP_DEFAULT_ETH_IRQ
  #define EMSESP_DEFAULT_ETH_IRQ -1 // Standardmäßig Polling, stabil ohne IRQ-Verkabelung
  #endif
  #ifndef EMSESP_DEFAULT_ETH_RST
  #define EMSESP_DEFAULT_ETH_RST -1
  #endif
  #ifndef EMSESP_DEFAULT_ETH_SCK
  #define EMSESP_DEFAULT_ETH_SCK -1
  #endif
  #ifndef EMSESP_DEFAULT_ETH_MISO
  #define EMSESP_DEFAULT_ETH_MISO -1
  #endif
  #ifndef EMSESP_DEFAULT_ETH_MOSI
  #define EMSESP_DEFAULT_ETH_MOSI -1
  #endif
  #ifndef EMSESP_DEFAULT_ETH_SPI_HOST
  #define EMSESP_DEFAULT_ETH_SPI_HOST 0 // SPI2_HOST
  #endif
  ```
* **Datei**: `src/web/WebSettingsService.cpp`
  - In `WebSettings::read(WebSettings & settings, JsonObject root)`:
    Serialisierung von `eth_cs`, `eth_irq`, `eth_rst`, `eth_sck`, `eth_miso`, `eth_mosi`, `eth_spi_host` in das JSON.
  - In `WebSettings::update(JsonObject root, WebSettings & settings)`:
    Einlesen der Felder mit Fallback auf Defaults:
    ```cpp
    settings.eth_cs       = root["eth_cs"] | EMSESP_DEFAULT_ETH_CS;
    settings.eth_irq      = root["eth_irq"] | EMSESP_DEFAULT_ETH_IRQ;
    settings.eth_rst      = root["eth_rst"] | EMSESP_DEFAULT_ETH_RST;
    settings.eth_sck      = root["eth_sck"] | EMSESP_DEFAULT_ETH_SCK;
    settings.eth_miso     = root["eth_miso"] | EMSESP_DEFAULT_ETH_MISO;
    settings.eth_mosi     = root["eth_mosi"] | EMSESP_DEFAULT_ETH_MOSI;
    settings.eth_spi_host = root["eth_spi_host"] | EMSESP_DEFAULT_ETH_SPI_HOST;
    ```

### 3.3 GPIO-Validierung & Ausschlusslogik
* **Datei**: `src/web/WebSettingsService.cpp`
* **Problem**: Bislang entfernt `WebSettings::update()` bei `settings.phy_type != PHY_TYPE_NONE` pauschal alle RMII-Pins (GPIO 18, 19, 21, 22, 23, 25, 26, 27 sowie 0/16/17) aus `valid_system_gpios_`.
* **Lösung**:
  - Unterscheidung zwischen RMII (`PHY_TYPE_LAN8720`, `TLK110`, `RTL8201`) und SPI (`PHY_TYPE_W5500`).
  - Bei `PHY_TYPE_W5500`:
    - RMII-Pins verbleiben verfügbar!
    - Nur die tatsächlich konfigurierten W5500-Pins (`eth_cs`, `eth_irq`, `eth_rst`, `eth_sck`, `eth_miso`, `eth_mosi`) werden validiert und aus den freien System-GPIOs reserviert.
    - Änderungen an diesen Pins setzen das `ChangeFlags::RESTART`-Flag.

### 3.4 PSRAM- und Phasen-Management
* **Datei**: `src/core/network.cpp`
* **Änderungen**:
  1. `Network::ethClockConflictsPsram()`:
     - W5500 hat **keinen** PSRAM-Taktkonflikt! Rückgabe von `false`, wenn `phy_type_ == PHY_type::PHY_TYPE_W5500`.
  2. `Network::initialPhase()`:
     - Wenn `phy_type_ == PHY_type::PHY_TYPE_W5500`, sofort `NetPhase::ETHERNET` starten.
     - Erweiterung der Target-Guards: W5500 ist nicht auf `CONFIG_IDF_TARGET_ESP32` beschränkt, sondern läuft auch auf ESP32-S3 (`CONFIG_IDF_TARGET_ESP32S3`).

### 3.5 Ethernet-Initialisierung (`Network::startEthernet`)
* **Datei**: `src/core/network.cpp`
* **Änderung**: Implementierung des W5500-Initialisierungspfads:
  ```cpp
  if (phy_type_ == PHY_type::PHY_TYPE_W5500) {
      // 1. Hardware Reset durchführen (falls RST Pin konfiguriert)
      if (eth_rst_ >= 0) {
          pinMode(eth_rst_, OUTPUT);
          digitalWrite(eth_rst_, LOW);
          delay(50);
          digitalWrite(eth_rst_, HIGH);
          delay(100);
      }

      // 2. Polling-Modus konfigurieren, falls kein Interrupt-Pin verkabelt ist
      if (eth_irq_ < 0) {
          ETH.setPollPeriod(10); // 10ms Polling
      }

      // 3. SPI Host festlegen (SPI2_HOST = HSPI / FSPI, SPI3_HOST = VSPI)
      spi_host_device_t host = (eth_spi_host_ == 1) ? SPI3_HOST : SPI2_HOST;

      // 4. Ethernet mit W5500 starten
      int32_t phy_addr = (eth_phy_addr_ > 0) ? eth_phy_addr_ : 1; // Standard W5500 Adresse ist 1
      if (ETH.begin(ETH_PHY_W5500, phy_addr, eth_cs_, eth_irq_, eth_rst_, host, eth_sck_, eth_miso_, eth_mosi_)) {
          ethernet_started_         = true;
          ethernet_init_failed_     = false;
          ethernet_connect_pending_ = true;
          // ... Hostname, IPv6 und statische IP wie gewohnt konfigurieren ...
      } else {
          ethernet_init_failed_ = true;
          LOG_ERROR("Failed to start W5500 Ethernet");
      }
  }
  ```

### 3.6 Recovery-Firmware
* **Datei**: `recovery/main.cpp`
* **Änderungen**:
  1. `struct Settings`: Hinzufügen von `eth_cs`, `eth_irq`, `eth_rst`, `eth_sck`, `eth_miso`, `eth_mosi`, `eth_spi_host`.
  2. `readSettings()`: Einlesen der neuen Werte aus `/config/emsespSettings.json`.
  3. `startEthernet()`: Verzweigung bei `settings.phy_type == 4`:
     - Initialisierung des W5500 analog zu `Network::startEthernet()`.
     - Ermöglicht Wiederherstellung und OTA-Updates auch über W5500-Verbindungen.

### 3.7 Board-Profile & Systeminformationen
* **Datei**: `src/core/system.cpp`
* **Änderungen**:
  - `System::load_board_profile()`:
    - Definition eines neuen Profils `W5500` oder `CUSTOM_W5500` mit empfohlenen Standard-Pins.
    - Unterstützung von erweiterten Profil-Daten (`data.size() > 10`) für SPI-Pins.
  - `System::system_info()` / REST-API:
    - Ausgabe der W5500-Konfigurationsparameter (CS, IRQ, RST, SPI Pins), wenn W5500 gewählt ist.
  - `show system` Console-Befehl: Anzeige des W5500-Status und der Pinbelegung.

### 3.8 Standalone-Mocks (Native Builds & CI)
* **Datei**: `lib_standalone/Network.h`
* **Änderungen**:
  - Hinzufügen von `ETH_PHY_W5500` zum Mock-Enum `eth_phy_type_t`.
  - Hinzufügen der SPI-Überladung von `ETHClass::begin()` in der Mock-Klasse, damit Host-Tests (`native`, `standalone`) fehlerfrei durchkompilieren.

### 3.9 Web-Interface (Frontend)
* **Dateien**:
  - `interface/src/app/main/types.ts`: Typdefinitionen erweitern um `eth_cs`, `eth_irq`, `eth_rst`, `eth_sck`, `eth_miso`, `eth_mosi`, `eth_spi_host`.
  - `interface/src/app/settings/ApplicationSettings.tsx`:
    - Auswahlfeld `phy_type`: Option `W5500` (Wert 4) ergänzen.
    - Dynamische Formularansicht:
      - Wenn `phy_type == 4`: Anzeige der SPI-Eingabefelder (CS GPIO, IRQ GPIO [-1 für Polling], RST GPIO, optionale SCK/MISO/MOSI-Overrides).
      - Wenn `phy_type` 1..3: Anzeige der bestehenden RMII-Felder (Power GPIO, PHY I2C Address, Clock Mode).
  - `interface/src/i18n/*/index.ts`: Lokalisierungs-Labels für die neuen W5500-Felder pflegen (Englisch, Deutsch, etc.).
  - `mock-api/restServer.ts`: Bereitstellung der Mock-Endpunkte für das WebUI-Development.

---

## 4. Hardware-Verdrahtung & Pin-Empfehlungen

### 4.1 ESP32 Classic (Standard-SPI vs. HSPI)
Auf dem klassischen ESP32 nutzen gängige EMS-ESP-Designs folgende Pins für den Bus und Sensoren:
- UART RX: GPIO 23
- UART TX: GPIO 5
- Dallas 1-Wire: GPIO 18
- LED: GPIO 2

Da der Standard-VSPI-Bus (GPIO 18, 19, 23, 5) mit Dallas (18), RX (23) und TX (5) kollidieren würde, empfiehlt sich **HSPI (SPI2_HOST)** oder frei gewählte GPIOs über die Matrix:
| W5500 Pin | ESP32 GPIO (HSPI Empfehlung) | ESP32 GPIO (Freie Matrix) | Funktion |
|---|---|---|---|
| **VCC** | 3.3V (min. 150-200mA stabil!) | 3.3V | Stromversorgung |
| **GND** | GND | GND | Masse |
| **MOSI** | GPIO 13 | z. B. GPIO 13 | SPI Data In |
| **MISO** | GPIO 12 | z. B. GPIO 12 | SPI Data Out |
| **SCLK** | GPIO 14 | z. B. GPIO 14 | SPI Clock |
| **CS / SS** | GPIO 15 | z. B. GPIO 15 / GPIO 27 | Chip Select |
| **INT / IRQ**| GPIO 4 (optional, -1 = Polling)| z. B. GPIO 4 | Interrupt |
| **RST** | GPIO 16 (oder EN/3.3V, -1) | z. B. GPIO 16 | Reset |

### 4.2 ESP32-S3
| W5500 Pin | ESP32-S3 GPIO Empfehlung |
|---|---|
| **MOSI** | GPIO 11 |
| **MISO** | GPIO 13 |
| **SCLK** | GPIO 12 |
| **CS** | GPIO 10 |
| **INT** | GPIO 14 (oder -1) |
| **RST** | -1 (Hardware Pull-Up) oder GPIO 21 |

---

## 5. Implementierungsphasen & Validierung

```
Phase 1: Backend Core & Konfiguration
 ├── PHY_type Enum (system.h)
 ├── WebSettings Felder & Defaults (WebSettingsService.h, default_settings.h)
 ├── JSON Serialisierung & Deserialisierung (WebSettingsService.cpp)
 └── GPIO Konfliktprüfung für SPI (WebSettingsService.cpp)

Phase 2: Netzwerk-Treiber & Lifecycle
 ├── W5500 Initialisierung in Network::startEthernet()
 ├── PSRAM Check Anpassung (Network::ethClockConflictsPsram())
 ├── Link- & Statusabfragen (Network::ethernet_status())
 └── Recovery-Firmware Unterstützung (recovery/main.cpp)

Phase 3: Web-Interface & Typisierung
 ├── TypeScript Typen (types.ts)
 ├── Formularansicht in ApplicationSettings.tsx (W5500 SPI vs. RMII)
 ├── i18n Übersetzungen
 └── Mock API Server Anpassung (restServer.ts)

Phase 4: Builds & Tests
 ├── lib_standalone Mocks (Network.h)
 ├── Native Tests & API Validierung
 ├── PlatformIO Build-Verifikation (ESP32 & ESP32-S3 Targets)
 └── End-to-End Test auf Hardware
```

---

## 6. Risiken und Absicherung

1. **Stromversorgung des W5500**:
   - *Risiko*: W5500 benötigt bis zu 150 mA bei aktiver Link-Verbindung. Eine schwache 3.3V-Schiene führt zu Brownout-Resets des ESP32.
   - *Maßnahme*: Dokumentation klarer Hardwarehinweise zur Stromversorgung.
2. **SPI-Bus-Kollisionen**:
   - *Risiko*: Falls andere SPI-Geräte (z. B. Displays, SD-Karten) auf demselben Bus liegen, muss CS sauber gehandhabt werden.
   - *Maßnahme*: Die GPIO-Validierung schließt Doppelbelegungen aus; CS wird bei Initialisierung sauber auf HIGH gehalten.
3. **Interrupt vs. Polling**:
   - *Risiko*: Manche günstige W5500-Module haben keinen INT-Pin herausgeführt oder der Pegel ist gestört.
   - *Maßnahme*: W5500 funktioniert in unserem Treiber vollwertig im Polling-Modus (`eth_irq = -1`), standardmäßig vorkonfiguriert mit `ETH.setPollPeriod(10)`.

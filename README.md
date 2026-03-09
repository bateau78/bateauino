Gaggia Classic Pro - ESP32-S3 Smart Mod

### Un sistema di controllo avanzato per macchine da caffè espresso basato su ESP32-S3 e display TFT ILI9341.

Questo progetto trasforma una macchina da caffè semi-automatica in una macchina "smart", aggiungendo un'interfaccia grafica per il monitoraggio in tempo reale di pressione, temperatura e tempi di estrazione, con una futura implementazione di controllo PID.

Funzionalità Attuali

* **Interfaccia a Stati:** Menù principale per la selezione delle modalità (Caffè, Vapore, Flush).
* **Monitoraggio Pressione:** Visualizzazione in tempo reale tramite sensore (simulato con potenziometro) con barra grafica dedicata.
* **Monitoraggio Temperatura:** Gestione separata per caldaia Caffè e Vapore.
* **Shot Timer Automatico:** Il cronometro dell'estrazione parte automaticamente quando la pressione supera i 2 bar.
* **Indicatori LED:** Feedback visivo per lo stato delle caldaie e l'attivazione della pompa.
* **Controllo a Pulsanti:** Navigazione tra i menù tramite 4 pulsanti fisici con logica anti-sfarfallio.

Hardware Utilizzato

* **Microcontrollore:** ESP32-S3 (Dual-Core, WiFi/Bluetooth).
* **Display:** TFT LCD 2.8" SPI (ILI9341) - Risoluzione 320x240.
* **Input:** 4x Pulsanti Momentanei, 3x Potenziometri (per simulazione sensori).
* **Output:** 3x LED (Caffè, Vapore, Pompa).

Schema Collegamenti (Pinout)

| Componente | Pin ESP32-S3 | Funzione |

Installazione e Test

1. Assicurarsi di avere installato l'**IDE di Arduino** o **VS Code + PlatformIO**.
2. Installare le librerie necessarie:
* `Adafruit GFX Library`
* `Adafruit ILI9341`


3. Caricare lo sketch `sketch.ino` sulla scheda ESP32-S3.
4. Per il test su simulatore, è possibile utilizzare il link al progetto su [Wokwi](https://wokwi.com).

Roadmap (Sviluppi Futuri)

* [ ] Implementazione algoritmo **PID** per il controllo preciso della temperatura.
* [ ] Profilazione della pressione (Pressure Profiling) tramite PWM sulla pompa.
* [ ] Integrazione sensore di peso via bilancia HX711.
* [ ] Interfaccia Web/App tramite WiFi per il settaggio dei parametri.

# Portable IoT pH & Water-Level Monitor

Alat portabel pemantau kualitas pH dan ketinggian air untuk **sawah, sumur, dan kolam ikan** berbasis **ESP32** dan modul seluler **SIM800L**. Perangkat mendukung mode **offline mandiri** di lapangan (LCD 16×2 I2C, indikator LED, buzzer, dan 5 tombol fisik) maupun **mode IoT online** melalui **Blynk** dan jaringan GSM.

---

## Fitur Utama

* **Mode Operasi Kontekstual (Offline):**
  * **SAWAH** (ambang aman pH `5.5 – 7.0`)
  * **SUMUR** (ambang aman pH `6.5 – 8.5`)
  * **KOLAM** (ambang aman pH `7.0 – 8.0`)
* **Mode IoT GSM (Blynk):** Tahan tombol `SAWAH` selama > 5 detik untuk mengaktifkan modul **SIM800L**, mengirim pembacaan pH, jarak air, tegangan & persentase baterai, serta mengontrol relay jarak jauh.
* **Kalibrasi pH Lapangan:** Tahan tombol `KALIBRASI` (3–5 detik) untuk mengkalibrasi offset buffer pH `6.86` dan menyimpannya ke memori non-volatil (`Preferences`).
* **Kontrol Pompa Manual / IoT:** Tahan tombol `KALIBRASI` > 5 detik (atau ubah via Blynk `V4`) untuk menyalakan/mematikan relay pompa (`Relay 2`).
* **Peringatan Lokal:** Indikator 3 LED (`Merah` = Asam, `Hijau` = Aman, `Biru` = Basa), buzzer 5 detik untuk kondisi tidak normal, dan saran awal di LCD.

---

## Struktur Repositori

```text
Portable-tool-for-measuring-pH-and-IOT-in-fish-ponds/
├── firmware/
│   ├── portable_ph_iot/
│   │   └── portable_ph_iot.ino    # Firmware utama sistem pH, ultrasonik, LCD, baterai & Blynk GSM
│   └── sim800l_at_test/
│       └── sim800l_at_test.ino    # Utilitas diagnostik AT-command SIM800L (CSQ, COPS, CREG, CBC)
├── hardware/
│   ├── schematic.png              # Skematik rangkaian EasyEDA (ESP32-DevKit V1 + PH-4502C + SIM800L)
│   └── schematic_sheet1.svg       # Ekspor skematik vektor SVG
├── .gitignore
├── LICENSE
└── README.md
```

---

## Skematik Perangkat Keras

![Skematik Portable IoT pH & Water Monitor](hardware/schematic.png)

### Pemetaan Pin ESP32 (`portable_ph_iot.ino`)

| Komponen / Fungsi | Pin ESP32 | Keterangan |
|---|---|---|
| Sensor pH (`PH-4502C`) | `GPIO36` (`VP`) | Input analog ADC |
| Monitoring Baterai | `GPIO34` | Pembagi tegangan 2:1 + faktor kalibrasi |
| Ultrasonik (`HC-SR04`) | `GPIO5` (`TRIG`), `GPIO19` (`ECHO`) | Jarak maks `200 cm` |
| Modem GSM (`SIM800L`) | `GPIO26` (`RX_GSM`), `GPIO27` (`TX_GSM`) | `HardwareSerial(2)` baud `9600` |
| LCD 16×2 I2C | `GPIO21` (`SDA`), `GPIO22` (`SCL`) | Alamat `0x27` |
| Relay 1 (Sistem/SIM800L) | `GPIO4` | Active LOW |
| Relay 2 (Pompa Air) | `GPIO18` | Active LOW |
| LED Status (`R / G / B`) | `GPIO15`, `GPIO14`, `GPIO2` | Masing-masing seri resistor `330 Ω` |
| Buzzer | `GPIO13` | Indikator tombol & alarm pH |
| Tombol Fisik (`Active LOW`) | `GPIO32` (`SAWAH/IoT`), `GPIO33` (`SUMUR`), `GPIO25` (`KOLAM`), `GPIO23` (`OK`), `GPIO17` (`KALIBRASI`) | `INPUT_PULLUP` |

---

## Pemetaan Virtual Pin Blynk

| Virtual Pin | Arah | Deskripsi |
|---|---|---|
| `V1` | ESP32 → Blynk | Nilai pH terkalibrasi |
| `V2` | ESP32 → Blynk | Ketinggian / jarak air (`cm`) |
| `V3` | Blynk → ESP32 | Kontrol Relay 1 (`1` = ON / LOW, `0` = OFF / HIGH) |
| `V4` | Dua arah | Kontrol & status Relay 2 (Pompa Air) |
| `V5` | ESP32 → Blynk | Tegangan baterai (`V`) |
| `V6` | ESP32 → Blynk | Persentase baterai (`%`) |

---

## Cara Menggunakan

1. Buka `firmware/portable_ph_iot/portable_ph_iot.ino` di **Arduino IDE** dengan board **ESP32 Dev Module**.
2. Pasang library yang dibutuhkan: `TinyGSM`, `Blynk`, `LiquidCrystal_I2C`, dan `NewPing` (`Wire` dan `Preferences` bawaan core ESP32).
3. Isi `BLYNK_TEMPLATE_ID`, `BLYNK_AUTH_TOKEN`, serta konfigurasi `apn`, `user`, dan `pass` sesuai operator kartu SIM Anda sebelum mengunggah firmware.
4. Untuk menguji koneksi modem SIM800L secara terpisah terlebih dahulu, gunakan sketch di `firmware/sim800l_at_test/sim800l_at_test.ino`.

---

## Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).

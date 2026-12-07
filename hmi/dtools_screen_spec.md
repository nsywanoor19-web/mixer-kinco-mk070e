# Panduan Pembuatan Layar HMI di Kinco DTools V4.5.0

Ikuti langkah ini persis pada **Kinco DTools V4.5.0.1** (`C:\Kinco\Kinco DTools V4.5.0\Kinco DTools.exe`):

## 1. Buat Project & Hubungkan HMI ke Internal PLC
1. Klik **File → New**, beri nama `Mixer_MK070E`, klik **OK**.
2. Di panel kiri (**Graph element window**):
   - Buka **Connector** → drag **Serial Port** ke area kerja tengah.
   - Buka **HMI** → drag **MK070E** ke area kerja, pilih **Horizontal (800×480)**, klik **OK**.
   - Buka **PLC** → drag **Kinco PLC Series** ke area kerja.
3. Hubungkan port **COM0** milik `MK070E` ke sisi kiri garis **Serial Port**, lalu hubungkan sisi kanan **Serial Port** ke **Kinco PLC Series** (sesuai manual MK070E hal. 20–21).

---

## 2. Desain Layar Utama (`Frame 0` — Resolusi `800×480`)

Buka `Frame 0`, buat latar belakang gelap/abu industri, lalu pasang komponen dari toolbox kanan dengan pengaturan berikut:

### A. Bagian Header (Atas: `Y = 10..65`)
| Komponen | Teks / Label | Alamat PLC | Posisi `(X, Y, W, H)` | Pengaturan |
| :--- | :--- | :--- | :--- | :--- |
| **Text / Label** | `KONTROL MESIN MIXER - MK070E` | — | `(20, 14, 480, 36)` | Font 20 Bold, Warna Kuning/Putih |
| **Bit Lamp** | `OVER-TEMP / SENSOR ERR` | `M0.2` (atau `Q0.3`) | `(540, 14, 240, 36)` | State 0: Hijau (`SYSTEM OK`), State 1: Merah (`ALARM SUHU / SENSOR`) |

### B. Panel Kiri — Kontrol Dinamo DC 24V 40W & Display RPM (`X = 20..385`)
| Komponen | Label | Alamat PLC | Data Type | Posisi `(X, Y, W, H)` | Pengaturan Penting |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Number Display** | `PUTARAN AKTUAL` | `VD110` | `32-bit Signed / Unsigned` | `(40, 95, 320, 75)` | Font 36 Bold, Suffix: ` RPM`, Digit: `5` |
| **Meter / Gauge** *(opsional)* | `RPM Gauge` | `VD110` | `32-bit` | `(40, 180, 160, 120)` | Min `0`, Max `3000` (sesuaikan RPM max motor) |
| **Number Input** | `TARGET SPEED (%)` | `VW100` | `16-bit Signed` | `(215, 210, 145, 50)` | Min `0`, Max `100`, Suffix: ` %` |
| **Slider / Bar** | `Speed Slider` | `VW100` | `16-bit Signed` | `(40, 315, 320, 34)` | Min `0`, Max `100` |
| **Bit Switch** | `MIXER START / STOP` | `M0.0` | `Bit` | `(40, 370, 200, 65)` | Type: **Toggle**, State 0: `START MIXER`, State 1: `STOP MIXER` (Hijau) |
| **Bit Lamp** | `Status Driver` | `Q0.1` | `Bit` | `(255, 370, 105, 65)` | State 0: `STOP`, State 1: `RUN` (Hijau) |

### C. Panel Kanan — Kontrol Suhu Ruang Type K (`X = 415..780`)
| Komponen | Label | Alamat PLC | Data Type | Posisi `(X, Y, W, H)` | Pengaturan Penting |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Number Display** | `SUHU RUANG AKTUAL` | `VW122` | `16-bit Signed` | `(435, 95, 325, 75)` | **Decimal: `1`** (`###.#`), Font 36 Bold, Suffix: ` °C` |
| **Number Input** | `TARGET SUHU (°C)` | `VW120` | `16-bit Signed` | `(435, 210, 155, 55)` | **Decimal: `1`**, Min `0.0`, Max `180.0`, Suffix: ` °C` |
| **Number Input** | `HISTERESIS (°C)` | `VW124` | `16-bit Signed` | `(605, 210, 155, 55)` | **Decimal: `1`**, Min `0.5`, Max `20.0`, Suffix: ` °C` |
| **Bit Switch** | `HEATER AUTO` | `M0.1` | `Bit` | `(435, 370, 200, 65)` | Type: **Toggle**, State 0: `HEATER OFF`, State 1: `HEATER ON` (Oranye) |
| **Bit Lamp** | `Elemen Heater` | `Q0.2` | `Bit` | `(650, 370, 110, 65)` | State 0: `OFF`, State 1: `HEATING` (Merah/Oranye) |

---

## 3. Compile & Download
1. Klik **Tools → Compile** di Kinco DTools dan pastikan `0 Errors`.
2. Hubungkan kabel USB Type-B ke port **USB SLAVE** pada MK070E-33DT, lalu klik **Download**.

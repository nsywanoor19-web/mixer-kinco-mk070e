# Kontrol Mesin Mixer — Kinco MK070E-33DT (HMI 7.0" + PLC)

Paket file siap-pakai untuk membangun sistem kontrol **mesin mixer**:
- **Kontrol Kecepatan Dinamo DC 24V 40W** melalui output `PWM0` (`Q0.0`)
- **Display RPM (Putaran)** melalui sensor proximity induktif PNP ke `HSC0` (`I0.1`)
- **Kontrol Suhu Ruangan Sensor Thermocouple Type K** via Transmitter `4–20 mA` ke `AIW0` + SSR-DA di `Q0.2`

> Semua alamat register dan terminal pada proyek ini sudah diverifikasi langsung terhadap **`HMI-PLC User Manual.pdf`** di instalasi `KincoBuilder V8.5` (`C:\Program Files (x86)\Kinco\KincoBuilderEn\`).

---

## Struktur Folder
- [plc/global_variables.csv](plc/global_variables.csv) — Tabel variabel global siap import ke **KincoBuilder V8.5**
- [plc/MAIN_il.txt](plc/MAIN_il.txt) — Program utama PLC dalam format **Instruction List (IL)**
- [plc/INT_0_il.txt](plc/INT_0_il.txt) — Subrutin interrupt `250 ms` untuk perhitungan RPM akurat
- [hmi/dtools_screen_spec.md](hmi/dtools_screen_spec.md) — Spesifikasi layar, tag, dan posisi komponen untuk **Kinco DTools V4.5.0**

---

## Wiring Terminal MK070E-33DT (Sesuai Manual Hal. 14 & 34)

| Bagian | Terminal MK070E-33DT | Koneksi Lapangan | Catatan Manual |
| :--- | :--- | :--- | :--- |
| **Power PLC** | `24V`, `0V`, `FG` | PSU DC 24V (min. 5A) & Grounding | Jangan gabung jalur daya motor berat tanpa fuse |
| **Common DI** | `1M` | `0V` (Mode Source / PNP) | Sensor Proximity PNP 3-kawat |
| **Sensor RPM** | `I0.1` | Output sinyal Proximity PNP | **Wajib `I0.1`** untuk `HSC0` Mode 0 (Manual hal. 34) |
| **E-Stop** | `I0.3` | Tombol Emergency Stop NC (`+24V`) | `1` = Aman, `0` = Stop Seketika |
| **Analog Suhu** | `A+`, `A-`, `RA` | Loop `4–20 mA` Transmitter Type K | Hubungkan `RA` ke `A+` sesuai diagram 2-wire hal. 14; set `AI1` ke `0–10V` di software |
| **Common DO** | `1L+`, `1L-` | `1L+` ke `+24V`, `1L-` ke `0V` | DO Transistor Source Type, maks. `200 mA/ch` |
| **PWM Motor** | `Q0.0` | Pin PWM Driver Motor DC 24V (min. 10A) | Beban `< 3 kΩ` untuk PWM; pakai resistor pembagi jika driver 5V |
| **Enable Driver** | `Q0.1` | Pin Enable / Relay Driver Motor DC | Memutus motor saat Stop / E-Stop |
| **Heater SSR** | `Q0.2` | Terminal `+` SSR-DA (`-` ke `0V`) | Output SSR ke Elemen Heater AC 220V via MCB |
| **Alarm** | `Q0.3` | Lampu / Buzzer DC 24V (`≤ 200 mA`) | Aktif jika Over-Temp (`≥ 180.0 °C`) atau sensor putus |

---

## Cara Memasukkan ke KincoBuilder V8.5 & Kinco DTools V4.5.0
1. Buka **KincoBuilder V8.5** (`KincoBuilderV85En.exe`), buat project baru dan pilih CPU **`MK070E-33DT`**.
2. Buka **Hardware Configuration**:
   - Tab **Local AI**: Channel 0 = **`[4,20]mA`**, Channel 1 = **`[0,10]V`** *(wajib agar channel kosong tidak memicu warning)*.
   - **HSC Wizard**: Aktifkan **`HSC0`**, Mode **`Mode 0`**, Start Method **`Run directly at PLC startup`**.
3. Buka **Global Variable** → klik kanan / **Import CSV** → pilih `plc/global_variables.csv`.
4. Buat Interrupt **`INT_0`**, ubah editor ke **IL**, lalu copy-paste isi `plc/INT_0_il.txt`.
5. Buka **`MAIN`**, ubah editor ke **IL**, lalu copy-paste isi `plc/MAIN_il.txt` → tekan **Compile** (0 Error) dan simpan file `.kpr` ke folder `plc/`.
6. Buka **Kinco DTools V4.5.0**, ikuti `hmi/dtools_screen_spec.md`, lalu simpan project DTools ke folder `hmi/`.

---

## Upload ke GitHub
Setelah Anda menyimpan file project dari KincoBuilder (`.kpr`) & Kinco DTools ke folder ini dan membuat repository kosong di GitHub:
```sh
git add .
git commit -m "Add KincoBuilder and Kinco DTools project files"
git remote add origin https://github.com/<username-anda>/<nama-repo>.git
git branch -M main
git push -u origin main
```

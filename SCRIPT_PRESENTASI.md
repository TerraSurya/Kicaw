# Script Presentasi — Smart Room Eco2

> **Mata Kuliah**: Internet of Things
> **Platform**: ESP32-C3 + Flutter Dashboard + Firebase + Supabase

---

## 1. PENDAHULUAN

### 1.1 Latar Belakang

Banyak ruangan — seperti laboratorium, ruang kelas, atau kantor — yang lampunya sering
**nyala terus** meskipun tidak ada orang. Ini menyebabkan pemborosan listrik dan emisi
karbon yang seharusnya bisa dicegah.

Proyek **Smart Room Eco2** hadir untuk menjawab masalah itu dengan:
1. Mendeteksi keberadaan orang secara otomatis menggunakan radar gelombang milimeter
2. Mengontrol lampu secara real-time (ON ketika ada orang, OFF ketika kosong)
3. Menghitung **energi yang dihemat** dan **CO2 yang dicegah**
4. Menampilkan semua data secara _real-time_ di dashboard Flutter

### 1.2 Tujuan Proyek

| Tujuan | Deskripsi |
|--------|-----------|
| Otomatisasi Lampu | Lampu menyala otomatis saat ruangan terisi, mati saat kosong |
| Monitoring Real-time | Pantau status ruangan, konsumsi energi, dan emisi CO2 via smartphone |
| Audit Energi | Hitung Wh yang dihemat dan CO2 yang dicegah secara akumulatif |
| Dual-Backend | Firebase untuk real-time, Supabase untuk historical analytics |

### 1.3 Komponen Utama Sistem

```
┌──────────────┐      ┌──────────────────┐      ┌──────────────────┐
│   ESP32-C3   │◄────►│   Firebase RTDB  │◄────►│ Flutter Dashboard│
│  (Firmware)  │      │  + Supabase      │      │   (Android/iOS)  │
│              │─────►│                  │      │                  │
│ Sensor: Radar│      │ Dual-write       │      │ 4 tabs:          │
│ Aktuator:    │      │ setiap 5 detik   │      │ Home, Statistics,│
│   Lampu 3W   │      │                  │      │ Carbon, Settings │
└──────────────┘      └──────────────────┘      └──────────────────┘
```

---

## 2. HARDWARE & SENSOR

### 2.1 Pinout ESP32-C3

| Komponen | Pin ESP32 | Interface |
|----------|-----------|-----------|
| HLK-LD2410C Radar (OUT) | GPIO 14 | Digital IN — HIGH = ada orang |
| HLK-LD2410C Radar (UART) | RX=GPIO 5, TX=GPIO 18 | Serial 115200 baud |
| Relay Module | GPIO 27 | Digital OUT — LOW = Lampu ON |
| Lampu LED | Via Relay | 3 Watt |

### 2.2 HLK-LD2410C — Radar 24GHz mmWave

- **Teknologi**: _Frequency-Modulated Continuous Wave_ (FMCW) 24 GHz
- **Kemampuan**: Mendeteksi manusia bergerak (_moving_) dan diam (_stationary_)
- **Jangkauan**: 0 – 9 meter (bisa dikonfigurasi)
- **Output**: Dua jalur — pin digital (HIGH/LOW) + UART
- **Konfigurasi**: Via aplikasi HLKRadarTool (BLE) dari Play Store

> **Catatan**: ESP32 membaca pin digital GPIO 14 untuk deteksi cepat.
> UART digunakan untuk konfigurasi radar (gate, sensitivitas, dsb).

### 2.3 Relay & Lampu

- Relay module aktif **LOW** — `LOW` = lampu ON, `HIGH` = lampu OFF
- Lampu LED 3 Watt sebagai beban
- Keputusan ON/OFF **sepenuhnya lokal** di ESP32 — tidak bergantung jaringan

---

## 3. LOGIKA ESP32 — PERHITUNGAN ENERGI & CO2

### 3.1 Algoritma Deteksi Keberadaan Orang

```
Loop setiap 50ms:
  baca GPIO 14 (PIN_RADAR)

  JIKA HIGH (terdeteksi):
      counter_high++
      counter_low = 0
      JIKA counter_high >= THRESHOLD (1):
          lampu = ON  (relay LOW)
          catat waktu mulai ON

  JIKA LOW (kosong):
      counter_low++
      counter_high = 0
      JIKA counter_low >= THRESHOLD (1):
          lampu = OFF (relay HIGH)
          HITUNG: energi & CO2 untuk sesi mati ini
          TAMBAHKAN ke total akumulatif
```

**Threshold = 1** — respons _near-instant_ (dalam 50ms).

### 3.2 Rumus Perhitungan Energi

```
DAYA_LAMPU = 3.0 Watt
FAKTOR_EMISI_GRID = 0.85 kg CO2 / kWh  (faktor grid Indonesia)

Ketika lampu OFF → ON (sesi mati selesai):
────────────────────────────────────────
durasi_ms   = millis() - waktuMulaiOFF
durasi_jam  = durasi_ms / 3.600.000

energi_Wh   = DAYA_LAMPU × durasi_jam
co2_mg      = (energi_Wh / 1000) × FAKTOR_EMISI_GRID × 1.000.000

totalEnergi_Wh += energi_Wh    (disimpan ke NVS flash)
totalCO2_mg    += co2_mg       (disimpan ke NVS flash)
```

### 3.3 Running Total (Sesi OFF Berlangsung)

Selama lampu masih mati, ESP32 menghitung estimasi _real-time_:

```
durasiMati_jam     = (millis() - waktuMulaiOFF) / 3.600.000
energiBerjalan_Wh  = 3.0 × durasiMati_jam
co2Berjalan_mg     = (energiBerjalan_Wh / 1000) × 0.85 × 1.000.000
```

Nilai ini dikirim ke cloud tiap 5 detik sebagai _real-time preview_.

### 3.4 Persistence — NVS Flash

- Total energi & CO2 disimpan ke **Non-Volatile Storage (NVS)** setiap 60 detik
- Key: `"wh"` dan `"co2"` di namespace `"energi"`
- Data tetap aman meskipun ESP32 mati/restart

### 3.5 Dual-Write ke Cloud (Setiap 5 Detik)

```
pushKeFirebase():
  ├── ruangan_01/status_lampu      → bool
  ├── ruangan_01/status_radar      → bool
  ├── ruangan_01/energi_dihemat_wh → float
  ├── ruangan_01/co2_dicegah_mg    → float
  ├── ruangan_01/last_heartbeat    → timestamp
  └── ruangan_01/waktu_mulai_mati  → timestamp

pushKeSupabase():
  ├── room_status (UPSERT)   → id=1
  ├── sensor_logs (INSERT)   → timestamp, suhu, CO2, motion, lamp
  └── activity_logs (INSERT) → lamp_on, lamp_off events
```

---

## 4. SCREEN 1 — HOME DASHBOARD

**File**: `lib/pages/home/home_page.dart`

### 4.1 StatusHeroCard

Menampilkan status utama ruangan:

| Status | Indikator |
|--------|-----------|
| **Occupied** ✅ | Hijau, ikon orang, lampu ON/OFF |
| **Empty** ❌ | Abu-abu, ikon kosong |
| **ESP32 Offline** ⚠️ | Peringatan, timestamp terakhir online |

- **Online detection**: Heartbeat timeout **15 detik**
- Sumber data: Firebase RTDB (`RealtimeService.liveStatusStream`)

### 4.2 EnergyGrid — Ringkasan Energi

4 kartu _MetricCard_ dalam grid 2×2:

| Metrik | Rumus | Satuan |
|--------|-------|--------|
| Energi Saved | Dari ESP32 `energi_dihemat_wh` | **Wh** |
| CO2 Prevented | Dari ESP32 `co2_dicegah_mg` | **mg** |
| Minutes Off | `whSaved / 3.0 × 60` | **menit** |
| Lamp Power | Konstanta | **3.0 W** |

### 4.3 WeeklyChart — Grafik 7 Hari

- **Jenis**: Bar chart (`fl_chart`)
- **Data**: `DailySummary.lampOnMinutes` dari Supabase
- **Sumbu X**: 7 hari terakhir (label hari)
- **Sumbu Y**: Menit lampu menyala

Makin rendah bar = makin hemat energi.

### 4.4 RecentActivity — Riwayat Aktivitas

- Dari Supabase `activity_logs` (5 detik polling)
- Setiap baris: ikon warna + event (lamp_on/lamp_off) + Wh/CO2 saved + timestamp WIB
- Warna: hijau untuk lamp_off (hemat), oranye untuk lamp_on

---

## 5. SCREEN 2 — STATISTICS

**File**: `lib/pages/statistics/statistics_page.dart`

### 5.1 MonthlyTargets — Target Bulanan

Dua progress bar:

| Target | Nilai | Sumber Data |
|--------|-------|-------------|
| CO2 Prevented | **50 g** | `FirestoreService.getMonthlyAggregate()` |
| Energy Saved | **1000 Wh** | dari daily_logs bulan ini |

**Rumus progress**:
```
co2Percent   = (totalCo2Gram / 50.0) × 100
energyPercent = (totalWhSaved / 1000.0) × 100
```

### 5.2 TrendLineChart — Grafik CO2 30 Hari

- **Jenis**: Line chart dengan _gradient fill_
- **Data**: Rata-rata CO2 ppm per hari dari Supabase `daily_summaries`
- **Sumbu X**: 30 hari terakhir
- **Sumbu Y**: CO2 ppm

### 5.3 AlltimeSummary — Ringkasan Sepanjang Masa

Tiga kartu:

```
totalLampOffMinutes = (totalDays × 1440) - totalLampMinutes
totalWhSaved       = totalLampOffMinutes × (3.0 / 60.0)
totalCo2Grams      = totalWhSaved × 0.85
```

| Kartu | Rumus |
|-------|-------|
| Total Sessions | Jumlah entri daily_logs |
| Hours Saved | `totalLampOffMinutes / 60` |
| CO2 Prevented | `totalCo2Grams` gram |

### 5.4 BestDayCard & EmissionFactor

- **Best Day**: Hari dengan motion events terbanyak
- **Emission Factor**: Grid factor Indonesia = **850 g CO2/kWh**

---

## 6. SCREEN 3 — CARBON

**File**: `lib/pages/carbon/carbon_page.dart`

### 6.1 TotalCo2Hero

Angka besar di tengah: **Total CO2 yang dicegah bulan ini** (gram).

Menggunakan data dari `CarbonService` yang membaca `daily_summaries` Supabase.

### 6.2 RealWorldEquivalents

Mengonversi CO2 yang dicegah ke analogi dunia nyata:

```
LED Bulb Hours = co2Grams × 0.85
Tree Days      = co2Grams × 0.05
```

Juga dari `CarbonService`:
```
treesEquivalent(co2Mg):
    (co2Mg / 1.000.000) / 21.0
    // 1 pohon menyerap ~21 kg CO2

carKmEquivalent(co2Mg):
    (co2Mg / 1.000.000) / 0.12
    // Mobil ~0.12 kg CO2 per km

phoneChargesEquivalent(wh):
    wh / 15.0
    // Baterai HP ~15 Wh
```

### 6.3 DailyCo2Chart

- **Jenis**: Bar chart 30 hari
- **Data**: CO2 ppm dari `sensor_logs`
- **Setiap bar**: Rata-rata CO2 per hari

### 6.4 EmissionInfo (Detail)

| Item | Nilai |
|------|-------|
| Rata-rata CO2 | dari sensor_logs |
| Grid Factor | **850 g CO2 / kWh** |
| Total Bulan Ini | gram CO2 |
| Lamp Cycles | jumlah ON/OFF |

---

## 7. SCREEN 4 — SETTINGS

**File**: `lib/pages/settings/settings_page.dart`

### 7.1 Device Section

Informasi perangkat:
- **ESP32-C3** — mikrokontroler
- **RTDB** — Firebase Realtime Database path `ruangan_01`
- **Room ID & Sensor ID** — identitas ruangan
- **Radar Config** — navigasi ke halaman petunjuk konfigurasi radar via HLKRadarTool

### 7.2 Theme Section

Toggle **Dark Mode** yang disimpan ke `SharedPreferences`. Seluruh tema (warna, card, chart) menyesuaikan secara real-time via `ThemeMode` di `MaterialApp`.

### 7.3 Firebase Section

Status koneksi Firebase — **live** via `FirebaseHealthService` yang melakukan GET ping ke RTDB setiap 10 detik. Stream `bool` → hijau/merah.

### 7.4 Supabase Section

Status koneksi Supabase — **live** via `SupabaseHealthService` yang melakukan HEAD request setiap 10 detik. Stream `bool` → hijau/merah.

### 7.5 About Section

- Versi aplikasi
- Platform (Android/iOS/Web)
- Tim pengembang

---

## 8. ARSITEKTUR DATA FLOW

### 8.1 Diagram Lengkap

```
                         ESP32-C3
                    ┌──────────────────┐
                    │  Loop 50ms       │
                    │  ────────────    │
  ┌──────────┐      │  baca GPIO 14    │      ┌──────────────┐
  │HLK-LD2410C│────►│  deteksi HIGH/LOW│      │   Firebase   │
  │Radar 24GHz│      │  counter debounce│─────►│  RTDB        │
  └──────────┘      │  relay ON/OFF    │      │  ruangan_01/ │
                     │  hitung energi   │      └──────┬───────┘
                     │  hitung CO2      │             │
                     │  simpan NVS      │      ┌──────┴───────┐
                     │  push tiap 5 detik│─────►│  Supabase    │
                     └──────────────────┘      │  PostgreSQL  │
                                               └──────┬───────┘
                                                      │
              ┌───────────────────────────────────────┼────────┐
              │              FLUTTER DASHBOARD         │        │
              │                                        ▼        │
              │  ┌─────────────────┐    ┌──────────────────┐    │
              │  │ RealtimeService  │    │ SupabaseService  │    │
              │  │(Firebase .onValue│    │(.stream + polling│    │
              │  │ + 5s re-eval)   │    │ 5 detik)         │    │
              │  └────────┬────────┘    └────────┬─────────┘    │
              │           │                      │              │
              │           ▼                      ▼              │
              │  ┌────────────────────────────────────────┐     │
              │  │         IndexedStack (4 tab)           │     │
              │  │  ┌──────┬───────┬──────┬────────┐      │     │
              │  │  │ Home │ Stats│Carbon│Settings│      │     │
              │  │  └──────┴───────┴──────┴────────┘      │     │
              │  └────────────────────────────────────────┘     │
              └─────────────────────────────────────────────────┘
```

### 8.2 Penjelasan Alur Data

1. **ESP32** membaca sensor radar setiap 50ms
2. Jika terdeteksi orang → lampu ON; jika kosong → lampu OFF + hitung energi
3. Setiap **5 detik**, ESP32 push data ke **Firebase RTDB** dan **Supabase** secara并行
4. **Flutter** membaca dari Firebase via _stream_ (real-time) dan dari Supabase via _stream_ + _polling_
5. Semua 4 tab di Flutter menggunakan **IndexedStack** — state tetap terjaga saat pindah tab
6. Jika ESP32 tidak mengirim heartbeat > 15 detik → status **Offline**

### 8.3 Teknologi yang Digunakan

| Layer | Teknologi |
|-------|-----------|
| Mikrokontroler | ESP32-C3 (RISC-V, WiFi built-in) |
| Firmware | Arduino Framework (C++) |
| Sensor | HLK-LD2410C 24GHz mmWave Radar |
| Cloud #1 | Firebase Realtime Database |
| Cloud #2 | Supabase (PostgreSQL + REST API) |
| Frontend | Flutter (Dart) |
| Charts | fl_chart |
| State Management | Dart Streams (broadcast StreamController) |
| Lokal Storage | SharedPreferences + NVS Flash |

---

## 9. KESIMPULAN

### 9.1 Apa yang sudah tercapai?

- ✅ Lampu otomatis ON/OFF berdasarkan deteksi keberadaan orang
- ✅ Perhitungan energi (Wh) dan CO2 dicegah secara akurat
- ✅ Dashboard real-time 4 layar dengan Flutter
- ✅ Dual-backend (Firebase + Supabase) untuk redundancy
- ✅ Data persist di NVS meskipun ESP32 restart
- ✅ Heartbeat monitoring — deteksi ESP32 offline dalam 15 detik

### 9.2 Potensi Pengembangan ke Depan

- Kontrol lampu manual dari Flutter (override otomatis)
- Multiple ruangan / multiple ESP32 dalam satu dashboard
- Ekspor laporan bulanan (PDF/CSV)
- Notifikasi push jika ESP32 offline terlalu lama
- Integrasi dengan sensor suhu & kelembaban tambahan
- Prediksi pemakaian energi berdasarkan riwayat (ML)

---

## 10. LAMPIRAN — KUMPULAN RUMUS LENGKAP

### A. ESP32 — Perhitungan Energi & CO2

```
RUMUS DASAR:
─────────────
energi_Wh = DAYA_LAMPU_Watt × durasi_jam
co2_mg    = (energi_Wh / 1000) × FAKTOR_EMISI × 1.000.000

KONSTANTA:
──────────
DAYA_LAMPU      = 3.0 Watt
FAKTOR_EMISI    = 0.85 kg CO2 / kWh (grid Indonesia)

KONVERSI WAKTU:
───────────────
durasi_jam = durasi_ms / 3.600.000
```

### B. Flutter — RealtimeService (Recalculation)

```
co2Mg        = (whSaved / 1000) × 0.85 × 1.000.000
minutesOff   = whSaved > 0 ? (whSaved / 3.0 × 60).round() : 0
```

### C. Flutter — CarbonService

```
whToCo2Mg(wh):
    → (wh / 1000) × 0.85 × 1.000.000

treesEquivalent(co2Mg):
    → (co2Mg / 1.000.000) / 21.0
    → 1 pohon menyerap ~21 kg CO2 per tahun

carKmEquivalent(co2Mg):
    → (co2Mg / 1.000.000) / 0.12
    → Mobil ~0.12 kg CO2 per km

phoneChargesEquivalent(wh):
    → wh / 15.0
    → Baterai smartphone ~15 Wh
```

### D. Flutter — Statistics Page

```
totalLampOffMinutes = (totalDays × 1440) - totalLampMinutes
totalWhSaved        = totalLampOffMinutes × (3.0 / 60.0)
totalCo2Grams       = totalWhSaved × 0.85

targetMonthlyCO2    = 50.0 gram
targetMonthlyEnergy = 1000.0 Wh

co2Percent   = (totalCo2Grams / 50.0) × 100
energyPercent = (totalWhSaved / 1000.0) × 100
```

### E. Flutter — Carbon Page (Real-World Equivalents)

```
bulbHours  = co2Grams × 0.85
treeDays   = co2Grams × 0.05
```

### F. ESP32 — Estimasi Jarak Radar

```
jarakCm = (maxGate × 75) + 37
         dimana maxGate = konfigurasi gate maksimum radar
```

### G. Threshold Online/Offline

```
ESP32 ONLINE  → lastHeartbeat < 15 detik yang lalu
ESP32 OFFLINE → lastHeartbeat >= 15 detik yang lalu
```

---

> **Script presentasi ini mencakup seluruh aspek teknis proyek Smart Room Eco2,
> mulai dari hardware ESP32, algoritma deteksi, perhitungan energi & CO2,
> hingga keempat layar Flutter dashboard beserta data flow-nya.**

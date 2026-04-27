# Praktikum 6 — Real-Time Analytics & Visualisasi Data Skala Besar

> **Nama:** Achmad Fauzil 'Adhim
> **NIM:** 230104040222 
> **Mata Kuliah:** Big Data Technology  
> **Program Studi:** Teknologi Informasi — UIN Antasari  
> **Dosen Pengampu:** Muhayat, M.IT  

---

## Deskripsi

Praktikum 6 merupakan kelanjutan dari Praktikum 5. Fokus ditingkatkan dari sekadar pipeline streaming menjadi **visualisasi data skala besar (large-scale streaming visualization)** yang responsif dan decision-oriented.

Use case yang digunakan adalah **Smart City: Mobilitas & Traffic** — mensimulasikan sistem monitoring lalu lintas kota secara real-time, seperti yang diterapkan pada Smart Traffic Control Room, ride-hailing analytics (Grab/Uber), dan City IoT Dashboard.

---

## Tujuan Praktikum

1. Mengembangkan visualisasi real-time berbasis streaming data
2. Mengintegrasikan pipeline: Spark Streaming → Data Lake (Parquet) → Dashboard (Streamlit)
3. Membangun dashboard skala besar (large-scale visualization)
4. Mengoptimalkan visualisasi agar tetap responsif pada data besar
5. Menghasilkan insight operasional real-time (decision-oriented)

---

## Tech Stack

| Komponen | Teknologi |
|---|---|
| Programming Language | Python |
| Development Environment | Linux Server (WSL) |
| Code Editor | VS Code (Remote WSL) |
| Distributed Processing | Apache Spark (PySpark) |
| Data Storage | Parquet Data Lake |
| Real-Time Visualization | Streamlit |

---

## Arsitektur Pipeline

```
Trip Generator (Streaming JSON)
        ↓
Spark Structured Streaming
        ↓
Parquet Data Lake (Serving Layer)
        ↓
Aggregation Layer (Windowing)
        ↓
Visualization Engine (Streamlit)
        ↓
Interactive Dashboard (Real-Time + Large Scale)
```

---

## Struktur Project

```
bigdata-project/
├── analytics/
│   └── transportation_analytics.py   # Analytics engine (diedit di Langkah 2)
├── alerts/
│   └── transportation_alert.py       # Alert system
├── dashboard/
│   └── dashboard_transportation.py   # Streamlit dashboard (diedit di Langkah 3-4)
├── scripts/
│   └── transportation/
│       ├── streaming_trip_layer.py   # Spark Structured Streaming
│       └── trip_generator.py         # Data producer / simulator
└── data/
    └── serving/
        └── transportation/           # Parquet output dari Spark
```

---

## Langkah-Langkah Praktikum

### Langkah 1 — Review Pipeline Praktikum 5

Pastikan semua komponen dari Praktikum 5 sudah berjalan sebelum memulai.

**Checklist:**
- [ ] File Parquet tersimpan di `data/serving/transportation/`
- [ ] Dashboard Streamlit dapat dibuka di browser
- [ ] Spark tidak menampilkan error di terminal

---

### Langkah 2 — Upgrade Analytics: Tambah Window Aggregation

Edit file: `analytics/transportation_analytics.py`

Tambahkan fungsi berikut di bagian bawah file (setelah `vehicle_distribution()`):

```python
# ==========================
# NEW (PRAKTIKUM 6)
# WINDOW AGGREGATION
# ==========================
def traffic_per_window(df):
    """
    Agregasi jumlah trip per menit (windowing).
    Digunakan untuk visualisasi skala besar (efficient rendering).
    """
    if df.empty:
        return None

    df["timestamp"] = pd.to_datetime(df["timestamp"])

    return df.set_index("timestamp") \
             .resample("1min") \
             .size()
```

> **Mengapa penting?** Fungsi ini mengubah data raw (ribuan baris) menjadi agregasi per menit sehingga grafik tetap ringan dan tidak crash saat data besar.

---

### Langkah 3 — Optimasi Dashboard: Tambah Streaming Visualization

Edit file: `dashboard/dashboard_transportation.py`

**3a.** Pastikan konfigurasi ini ada di bagian `# CONFIG`:

```python
DATA_PATH = "data/serving/transportation"
REFRESH_INTERVAL = 5  # refresh setiap 5 detik
```

**3b.** Setelah `df = ta.preprocess(df)`, tambahkan downsampling:

```python
# OPTIMASI BIG DATA
# Ambil subset data agar visualisasi tidak berat
df_sample = df.tail(1000)
```

**3c.** Di dalam blok `try` visualisasi, tambahkan grafik Traffic Window (BARU):

```python
# 1. TRAFFIC WINDOW (NEW - PRAKTIKUM 6)
st.subheader("Real-Time Traffic (Window Aggregation)")

traffic_window = ta.traffic_per_window(df)

if traffic_window is not None:
    st.line_chart(traffic_window)
```

---

### Langkah 4 — Tambahkan Visualisasi Skala Besar

Tambahkan 4 komponen berikut ke dashboard (semua menggunakan `df_sample`):

**Komponen 2 — Fare per Location:**

```python
with col1:
    st.subheader("Fare per Location")
    st.bar_chart(ta.fare_per_location(df_sample))
```

**Komponen 3 — Vehicle Distribution:**

```python
with col2:
    st.subheader("Vehicle Distribution")
    st.bar_chart(ta.vehicle_distribution(df_sample))
```

**Komponen 4 — Mobility Trend:**

```python
st.subheader("Mobility Trend (Optimized)")
st.line_chart(ta.mobility_trend(df_sample))
```

**Komponen 5 — Live Data Table (LIMITED):**

```python
st.subheader("Live Trip Data (Limited View)")
st.dataframe(df_sample.tail(50))
```

> **Perhatian:** Jangan pernah menulis `st.dataframe(df)` tanpa batasan. Selalu gunakan `.tail(N)` untuk menghindari browser freeze saat data sudah jutaan baris.

---

### Langkah 5 — Optimasi Performa

Pastikan semua teknik optimasi berikut diterapkan dalam `dashboard_transportation.py`:

```python
REFRESH_INTERVAL = 5            # auto-refresh tiap 5 detik

df_sample = df.tail(1000)       # Teknik 1: Downsampling

traffic_window = ta.traffic_per_window(df)     # Teknik 2: Window Aggregation

ta.fare_per_location(df_sample)                # Teknik 3: GroupBy Aggregation
ta.vehicle_distribution(df_sample)

st.dataframe(df_sample.tail(50))               # Teknik 4: Limited Table

time.sleep(REFRESH_INTERVAL)                   # Teknik 5: Sleep antar loop
```

---

### Langkah 6 — Jalankan Sistem (3 Terminal)

> **Urutan wajib:** Streaming → Generator → Dashboard

**Terminal 1 — Spark Structured Streaming:**

```bash
cd ~/bigdata-project
spark-submit scripts/transportation/streaming_trip_layer.py
```

Tunggu hingga muncul output `Streaming query started` sebelum lanjut.

**Terminal 2 — Trip Generator:**

```bash
python scripts/transportation/trip_generator.py
```

Pastikan terlihat log trip yang di-generate secara terus-menerus.

**Terminal 3 — Streamlit Dashboard:**

```bash
streamlit run dashboard/dashboard_transportation.py
```

Buka browser ke `http://localhost:8501`.

---

### Langkah 7 — Validasi

Dashboard harus menampilkan semua komponen berikut tanpa lag:

- [ ] KPI Metrics: Total Trips, Total Fare, Top Location
- [ ] Traffic Alerts aktif (High traffic volume / High fare)
- [ ] Grafik Traffic Window (line chart per menit)
- [ ] Fare per Location (bar chart)
- [ ] Vehicle Distribution (bar chart)
- [ ] Mobility Trend (line chart)
- [ ] Tabel Live Data (max 50 baris)
- [ ] Auto-refresh terjadi setiap ~5 detik
- [ ] Data Parquet terus bertambah di `data/serving/transportation/`

---

## Konsep Kunci

### Window Aggregation
Teknik mengelompokkan data berdasarkan interval waktu (misal: per 1 menit) menggunakan `.resample()`. Ini adalah kunci agar grafik tidak overload saat memproses jutaan baris data streaming.

### Data Downsampling
Mengambil subset data terbaru (`df.tail(1000)`) agar visualisasi tetap cepat tanpa mengorbankan relevansi informasi.

### Incremental Visualization
Dashboard hanya memperbarui data terbaru (bukan reload semua data dari awal) dengan memanfaatkan `st.empty()` dan `placeholder.container()`.

---

## Troubleshooting

| Masalah | Kemungkinan Penyebab | Solusi |
|---|---|---|
| Dashboard menampilkan "Waiting for data..." | Spark belum menulis data ke Parquet | Pastikan Terminal 1 sudah running, tunggu beberapa detik |
| `AttributeError: module has no attribute traffic_per_window` | Fungsi di Langkah 2 belum disimpan | Simpan file `transportation_analytics.py` lalu restart dashboard |
| Dashboard sangat lambat / freeze | Data ditampilkan tanpa batasan | Pastikan selalu menggunakan `df_sample = df.tail(1000)` |
| Spark error `java.lang.Exception` | Port atau checkpoint konflik | Hentikan semua proses Spark, hapus folder checkpoint, lalu restart |
| Generator tidak menghasilkan data | Kafka / socket belum tersedia | Periksa konfigurasi koneksi di `trip_generator.py` |

---

## Referensi

- [Apache Spark Structured Streaming Documentation](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html)
- [Streamlit Documentation](https://docs.streamlit.io)
- [Pandas Resample Documentation](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.resample.html)

---

> *"Dalam Big Data, visualisasi bukan hanya menampilkan data, tetapi mengubah data menjadi keputusan secara real-time."*  
> — Modul Praktikum 6, Big Data Technology 2026
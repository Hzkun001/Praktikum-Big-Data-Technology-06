# Praktikum Big Data 06

Repository ini berisi implementasi **Praktikum Big Data 6** dengan skenario streaming data transportasi menggunakan **PySpark Structured Streaming**. Data trip di-generate secara real-time, diproses menjadi insight analitik, lalu divisualisasikan melalui dashboard.

## Teknologi

- Python
- PySpark Structured Streaming
- Streamlit

## Struktur Proyek

- `scripts/transportation/`: generator data trip dan pipeline streaming
- `analytics/`: modul analitik transportasi
- `alerts/`: modul alert/monitoring
- `dashboard/`: aplikasi dashboard Streamlit
- `stream_data/transportation/`: sumber data trip simulasi (`trip_*.json`)
- `data/`: checkpoint dan serving layer hasil streaming

## Cara Menjalankan

Jalankan masing-masing proses di terminal terpisah:

```bash
python scripts/transportation/trip_generator.py
```

```bash
spark-submit scripts/transportation/streaming_trip_layer.py
```

```bash
streamlit run dashboard/dashboard_transportation.py
```

## Tujuan Praktikum

- Mensimulasikan aliran data transportasi secara real-time.
- Mengolah data streaming menjadi metrik operasional.
- Menampilkan hasil pemrosesan pada dashboard interaktif.
- Menyediakan dasar monitoring melalui modul alert.

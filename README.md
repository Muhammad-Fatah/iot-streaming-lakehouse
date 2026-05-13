# IoT Streaming Lakehouse

Pipeline ingestion data real-time yang mendemonstrasikan streaming data sensor IoT menggunakan Apache Kafka dan Delta Lake untuk implementasi arsitektur lakehouse.

## 📋 Gambaran Umum

Proyek ini menampilkan pipeline data IoT lengkap yang mensimulasikan ingestion data sensor dari berbagai perangkat IoT, melakukan streaming melalui Apache Kafka, dan menyimpannya dalam arsitektur lakehouse berbasis Delta Lake. Implementasi ini mencakup pola producer-consumer, pemrosesan data real-time, dan penyimpanan persisten di layer bronze dari lakehouse modern.

## 🚀 Fitur

- **Ingestion Data Real-time**: Streaming kontinyu data sensor IoT menggunakan Apache Kafka
- **Arsitektur Lakehouse**: Penyimpanan data dalam format Delta Lake dengan transaksi ACID
- **Simulasi IoT**: Generasi data sensor yang realistis (suhu, lokasi, ID sensor)
- **Desain Skalabel**: Arsitektur producer-consumer dengan pemrosesan background
- **Persistensi Data**: Penyimpanan data yang andal dengan enrichment metadata
- **Kemampuan Query**: Integrasi dengan DuckDB untuk query analitik

## 🏗️ Arsitektur

```
Sensor IoT → Kafka Producer → Apache Kafka → Kafka Consumer → Delta Lake (Bronze Layer)
```

### Komponen

1. **Kafka Producer**: Mensimulasikan generasi data sensor IoT dan publishing ke topik Kafka
2. **Apache Kafka**: Message broker yang menangani streaming data real-time
3. **Kafka Consumer**: Memproses pesan masuk dan mentransformasi data
4. **Delta Lake**: Layer penyimpanan yang compliant ACID untuk data terstruktur
5. **Metadata Enrichment**: Penambahan timestamp otomatis untuk lineage data

## 📋 Prasyarat

- Python 3.8+
- Java 8+ (diperlukan untuk Apache Kafka)
- Koneksi internet untuk mengunduh binary Kafka

## 🛠️ Instalasi

1. **Clone repository**:

   ```bash
   git clone <repository-url>
   cd iot-streaming-lakehouse
   ```

2. **Install dependensi Python**:

   ```bash
   pip install -r requirements.txt
   ```

3. **Install Java (jika belum terinstall)**:

   ```bash
   # Ubuntu/Debian
   sudo apt-get update
   sudo apt-get install openjdk-8-jdk-headless

   # macOS
   brew install openjdk@8

   # Windows - Download dari situs Oracle
   ```

## 🚀 Penggunaan

1. **Jalankan Jupyter Notebook**:

   ```bash
   jupyter notebook Realtime_Ingestion_Kafka.ipynb
   ```

2. **Eksekusi cell sesuai urutan**:
   - **Bagian Setup**: Install dependensi dan menjalankan service Kafka
   - **Bagian Implementasi**: Mendefinisikan fungsi producer, consumer, dan lakehouse
   - **Bagian Eksekusi**: Menjalankan pipeline data lengkap

3. **Monitor output**:
   - Log server Kafka tersedia di `zookeeper.log` dan `kafka.log`
   - Data yang diproses akan disimpan di direktori `lakehouse_kafka/bronze`

## 📊 Alur Data

1. **Generasi Data**: Sensor IoT mensimulasikan pembacaan suhu dari berbagai lokasi
2. **Publishing**: Producer mengirim data berformat JSON ke topik Kafka `sensor-data-topic`
3. **Consumption**: Consumer memproses pesan secara real-time
4. **Penyimpanan**: Data diperkaya dengan timestamp ingestion dan disimpan dalam format Delta Lake
5. **Persistensi**: Data tetap tersedia untuk analitik dan pemrosesan downstream

### Struktur Data Contoh

```json
{
  "sensor_id": "S1",
  "temp": 30.5,
  "loc": "Warehouse",
  "_ingest_timestamp": "2024-01-15T10:30:00.000Z"
}
```

## 🛠️ Teknologi yang Digunakan

- **Apache Kafka**: Platform streaming terdistribusi untuk pipeline data real-time
- **Delta Lake**: Layer penyimpanan yang menyediakan transaksi ACID pada penyimpanan cloud
- **DuckDB**: Database analitik untuk query data lakehouse
- **Python**: Bahasa pemrograman utama
  - `kafka-python`: Library klien Kafka
  - `deltalake`: Binding Python untuk Delta Lake
  - `pandas`: Manipulasi dan analisis data
- **Jupyter Notebook**: Environment pengembangan interaktif

## 📁 Struktur Proyek

```
iot-streaming-lakehouse/
├── README.md                           # Dokumentasi proyek
├── Realtime_Ingestion_Kafka.ipynb     # Notebook implementasi utama
├── requirements.txt                    # Dependensi Python
└── lakehouse_kafka/                    # Direktori penyimpanan data (dibuat saat runtime)
    └── bronze/                        # Tabel Delta Lake layer bronze
```

## 🔧 Konfigurasi

### Pengaturan Kafka

- **Topik**: `sensor-data-topic`
- **Partisi**: 1 (partisi tunggal untuk kesederhanaan)
- **Faktor Replikasi**: 1 (setup development)
- **Bootstrap Servers**: `localhost:9092`

### Pengaturan Lakehouse

- **Format Penyimpanan**: Delta Lake
- **Layer**: Bronze (data mentah)
- **Lokasi**: `./lakehouse_kafka/bronze`

## 📈 Monitoring & Troubleshooting

- **Log Kafka**: Periksa `zookeeper.log` dan `kafka.log` untuk status server
- **Timeout Consumer**: Ditetapkan 10 detik untuk shutdown otomatis
- **Manajemen Thread**: Menggunakan threading Python untuk pemrosesan konkuren
- **Penanganan Error**: Penanganan graceful untuk error koneksi dan pemrosesan

## 🤝 Kontribusi

1. Fork repository
2. Buat branch fitur (`git checkout -b fitur/fitur-hebat`)
3. Commit perubahan Anda (`git commit -m 'Tambah fitur hebat'`)
4. Push ke branch (`git push origin fitur/fitur-hebat`)
5. Buka Pull Request

## 📄 Lisensi

Proyek ini dilisensikan di bawah Lisensi MIT - lihat file LICENSE untuk detail.

## 📚 Sumber Tambahan

- [Dokumentasi Apache Kafka](https://kafka.apache.org/documentation/)
- [Dokumentasi Delta Lake](https://delta.io/)
- [Dokumentasi DuckDB](https://duckdb.org/)
- [Arsitektur Lakehouse](https://www.databricks.com/glossary/lakehouse)

---

**Catatan**: Implementasi ini dirancang untuk development dan demonstrasi. Untuk deployment production, pertimbangkan menggunakan layanan Kafka terkelola (Amazon MSK, Confluent Cloud) dan penyimpanan cloud (S3, ADLS) untuk layer lakehouse.

### Sample Data Structure

```json
{
  "sensor_id": "S1",
  "temp": 30.5,
  "loc": "Warehouse",
  "_ingest_timestamp": "2024-01-15T10:30:00.000Z"
}
```

## 🛠️ Technologies Used

- **Apache Kafka**: Distributed streaming platform for real-time data pipelines
- **Delta Lake**: Storage layer providing ACID transactions on cloud storage
- **DuckDB**: Analytical database for querying lakehouse data
- **Python**: Core programming language
  - `kafka-python`: Kafka client library
  - `deltalake`: Delta Lake Python bindings
  - `pandas`: Data manipulation and analysis
- **Jupyter Notebook**: Interactive development environment

## 📁 Project Structure

```
iot-streaming-lakehouse/
├── README.md                           # Project documentation
├── Realtime_Ingestion_Kafka.ipynb     # Main implementation notebook
├── requirements.txt                    # Python dependencies
└── lakehouse_kafka/                    # Data storage directory (created at runtime)
    └── bronze/                        # Bronze layer Delta Lake tables
```

## 🔧 Configuration

### Kafka Settings

- **Topic**: `sensor-data-topic`
- **Partitions**: 1 (single partition for simplicity)
- **Replication Factor**: 1 (development setup)
- **Bootstrap Servers**: `localhost:9092`

### Lakehouse Settings

- **Storage Format**: Delta Lake
- **Layer**: Bronze (raw data)
- **Location**: `./lakehouse_kafka/bronze`

## 📈 Monitoring & Troubleshooting

- **Kafka Logs**: Check `zookeeper.log` and `kafka.log` for server status
- **Consumer Timeout**: Set to 10 seconds for automatic shutdown
- **Thread Management**: Uses Python threading for concurrent processing
- **Error Handling**: Graceful handling of connection and processing errors

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📚 Additional Resources

- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [Delta Lake Documentation](https://delta.io/)
- [DuckDB Documentation](https://duckdb.org/)
- [Lakehouse Architecture](https://www.databricks.com/glossary/lakehouse)

---


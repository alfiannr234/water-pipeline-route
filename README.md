<div align="center">

<a href="results/figures/peta_pipa_air_mst.png">
  <img src="results/figures/peta_pipa_air_mst.png" alt="Peta jaringan jalan OpenStreetMap dan tata letak pipa MST kawasan Jebres, Surakarta" width="760">
</a>

# Optimasi Rute Pipa Distribusi Air Bersih Berbasis Data OpenStreetMap Menggunakan Algoritma Prim dan Kruskal

### Kelompok 8

Repository ini berisi implementasi *source code* Final Project mata kuliah **Desain dan Analisis Algoritma** (S1 Informatika, Universitas Sebelas Maret). Program mengimplementasikan algoritma *Greedy* **Prim** versi *Binary Min-Heap* (`O(E log V)`), **Prim** versi larik (`O(V²)`), dan **Kruskal** (*Disjoint Set Union*, `O(E log E)`) secara manual untuk mencari *Minimum Spanning Tree* (MST) pada peta jalan asli dari OpenStreetMap di kawasan permukiman Kecamatan Jebres, Surakarta, sekaligus melakukan pengujian skalabilitas waktu eksekusi dan memori puncak pada *Sparse Graph* dan *Dense Graph*.

<br>

[![Python](https://img.shields.io/badge/Python-3.8%2B%20(diuji%203.13%20%7C%203.14)-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![OSMnx](https://img.shields.io/badge/OSMnx-OpenStreetMap%20Graph-7EBC6F?logo=openstreetmap&logoColor=white)](https://osmnx.readthedocs.io/)
[![NetworkX](https://img.shields.io/badge/NetworkX-Graph%20Processing-2C5AA0)](https://networkx.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualisasi%20Peta%20%26%20Grafik-11557C)](https://matplotlib.org/)
[![Algoritma](https://img.shields.io/badge/Algoritma-Implementasi%20Manual%20Python-2E7D32)](#arsitektur-proyek)

</div>

---

## Video Presentasi dan Dokumen

**Link Video:** https://drive.google.com/file/d/1pFo_1R_xil0CMI35vWKzLC8ebeCAOR57/view?usp=drive_link

**Dokumen:** [Artikel / Paper (PDF)](Artikel_Optimasi_Rute_Pipa_Air_Prim_Kruskal.pdf) · [Naskah Artikel (DOCX)](paper/Artikel_Optimasi_Rute_Pipa_Air_Prim_Kruskal.docx) · [Slide Presentasi (PDF)](PPT%20-%20Tata%20Letak%20Pipa%20Air%20Bersih_%20Prim%20_%20Kruskal.pdf) · [Daftar Pustaka Terverifikasi](LITERATURE.md) · [Jurnal Bengawan Solo (Sinta 4)](https://jurnal.surakarta.go.id/index.php/jbs)

---

## Anggota Kelompok

Program Studi S1 Informatika, Fakultas Teknologi Informasi dan Sains Data, Universitas Sebelas Maret.

| No | Nama | NIM |
|---|---|---|
| 1 | Rasyid Yusuf Sugiyono | L0125028 |
| 2 | Miftahul Habibi | L0125084 |
| 3 | Alfian Naufal Rabbani | L0125125 |

---

## Daftar Isi

1. [Deskripsi Proyek](#deskripsi-proyek)
2. [Arsitektur Proyek](#arsitektur-proyek)
3. [Struktur Proyek](#struktur-proyek)
4. [Prasyarat Sistem](#prasyarat-sistem)
5. [Instalasi dan Cara Menjalankan](#instalasi-dan-cara-menjalankan)
6. [Panduan Penggunaan](#panduan-penggunaan)
7. [Data dan Skenario Pengujian](#data-dan-skenario-pengujian)
8. [Hasil Eksperimen](#hasil-eksperimen)
9. [Detail Teknis](#detail-teknis)
10. [Daftar Pustaka](#daftar-pustaka)

---

## Deskripsi Proyek

Proyek ini memodelkan perencanaan tata letak pipa distribusi air bersih tahap awal sebagai masalah *Minimum Spanning Tree* (MST) pada graf jaringan jalan OpenStreetMap, lalu membandingkan secara empiris tiga implementasi algoritma MST yang ditulis manual dalam Python:

| Algoritma | Strategi | Struktur Data Utama | Kompleksitas Waktu | Ruang Tambahan |
|---|---|---|---|---|
| **Prim (Binary Min-Heap, lazy)** | Menumbuhkan satu pohon dari simpul sumber | *Adjacency list* dan `heapq` | `O(E log V)` | `O(E)` |
| **Prim (Larik / Array-based)** | Pemindaian linear nilai `key` minimum di luar pohon | *Adjacency list* dan larik `key` | `O(V²)` | `O(V)` |
| **Kruskal (DSU)** | Mengurutkan sisi menaik lalu menyaring siklus | *Edge list* dan *Disjoint Set Union* | `O(E log E)` | `O(V + E)` |

**Latar belakang.** RPJMN 2025-2029 menetapkan target akses air minum jaringan perpipaan sebesar 40,2% rumah tangga pada akhir 2029, sementara capaian pertengahan 2026 baru sekitar 30,15%. Di Kota Surakarta, Perumda Air Minum Toya Wening juga masih menghadapi tantangan sarana fisik dan tingkat air tak berekening (*non-revenue water*) sebesar 44,16%. Karena biaya pengadaan dan pemasangan pipa sebanding dengan panjang pipa yang digelar, jaringan jalan OpenStreetMap dimodelkan sebagai graf berbobot tak berarah `G = (V, E)` dengan bobot berupa panjang ruas jalan dalam meter untuk menentukan batas bawah panjang pipa distribusi.

**Pertanyaan yang dijawab:**
1. Berapa batas bawah panjang tata letak pipa distribusi air pada jaringan jalan OpenStreetMap kawasan Jebres, Surakarta, dan apa makna selisih panjangnya terhadap total ruas jalan kandidat?
2. Bagaimana pengaruh perluasan radius (300 m, 500 m, 1.000 m) dan pemilihan tipe jaringan (`all` vs `drive`) terhadap jumlah simpul, proporsi ruas penutup *loop*, dan panjang MST?
3. Bagaimana perbandingan waktu eksekusi dan memori puncak antara Prim *heap*, Prim larik, dan Kruskal pada graf jaringan jalan (*sparse*) maupun graf sintetis *sparse* dan *dense*?
4. Pada kondisi kepadatan graf seperti apa pilihan algoritma MST mulai berdampak secara praktis?

**Temuan utama** (lihat [Hasil Eksperimen](#hasil-eksperimen)):
- Pada skenario utama Jebres radius 500 m (`all`, `V = 356`, `E = 447`), ketiga implementasi menghasilkan MST identik sepanjang **13.358,49 m** (355 sisi), atau **37,51%** lebih pendek dari total seluruh ruas kandidat (21.376,14 m). Selisih ini setara dengan **92 ruas penutup loop** (`E - V + 1`) yang pasti dibuang oleh *tree*, sehingga MST dibaca sebagai batas bawah panjang pipa dan bukan penghematan terhadap rancangan nyata.
- Pada keempat skenario jaringan jalan OSM (`E/V` antara 1,13 hingga 1,30), Prim *heap* dan Kruskal selesai di bawah 1,15 ms, sedangkan Prim larik selesai paling lama 30,16 ms (pada perangkat uji di `environment.json`). Untuk graf jalan, pilihan algoritma tidak memengaruhi perencanaan secara praktis.
- Pada graf sintetis padat (`V = 2.000`, `E = 799.600`), **Kruskal** mencapai median waktu terendah (**230,97 ms** dibanding 461,98 ms untuk Prim larik dan 647,54 ms untuk Prim *heap*), sementara **Prim larik** memakai memori puncak paling kecil (**370,76 KB**, sekitar 51 kali lebih hemat daripada Kruskal dan 169 kali lebih hemat daripada Prim *heap* versi *lazy*).

---

## Arsitektur Proyek

Alur kerja proyek terdiri atas empat tahap: akuisisi atau pembangkitan graf, eksekusi tiga algoritma MST, evaluasi kinerja beserta penghitung struktural, serta ekspor tabel dan visualisasi.

```mermaid
flowchart LR
    subgraph A["1. Akuisisi dan Pembangkitan Graf"]
        OSM["osm_loader.py (unduh peta OSMnx, bersihkan ke simple undirected LCC)"]
        GEN["graph_gen.py (graf acak terhubung sparse dan dense, seed 42)"]
    end
    subgraph B["2. Algoritma MST"]
        PH["prim.py (Prim lazy Binary Min-Heap)"]
        PA["prim_array.py (Prim larik tanpa heap)"]
        KR["kruskal.py + disjoint_set.py (Kruskal + DSU)"]
    end
    subgraph C["3. Evaluasi dan Instrumentasi"]
        BM["benchmark.py (perf_counter, tracemalloc, validasi bobot)"]
        INS["instrument.py (push/max heap Prim dan scan sisi Kruskal)"]
    end
    subgraph D["4. Orkestrasi dan Output"]
        MAIN["main.py (CLI entrypoint)"]
        TAB["results/tables/ (JSON, CSV, TXT)"]
        VIS["visualizer.py (peta OSM vs MST dan grafik 2x2)"]
        FIG["results/figures/ (PNG 300 dpi)"]
    end
    MAIN --> OSM
    MAIN --> GEN
    OSM --> BM
    GEN --> BM
    PH --> BM
    PA --> BM
    KR --> BM
    INS --> BM
    BM --> TAB
    BM --> VIS --> FIG
```

| Modul | Tanggung Jawab |
|---|---|
| [`main.py`](main.py) | Titik masuk CLI (`--repeats`, `--skip-osm`), mengatur koordinat dan skenario studi kasus, menjalankan evaluasi OSM dan skalabilitas, lalu menyimpan hasil tabel serta gambar. |
| [`src/data/osm_loader.py`](src/data/osm_loader.py) | Mengunduh jaringan jalan dari OpenStreetMap melalui `osmnx.graph_from_point`, menghapus arah dan *self-loop*, mempertahankan sisi terpendek untuk sisi ganda, mengambil *Largest Connected Component*, dan memetakan simpul terdekat dari koordinat sumber (`nearest_node_index`). |
| [`src/data/graph_gen.py`](src/data/graph_gen.py) | Membangkitkan graf terhubung acak dengan *spanning tree* dasar lalu menambah sisi acak hingga mencapai target kepadatan `sparse` (`E = 1,5V`) atau `dense` (`40%` dari `V(V - 1)/2`). |
| [`src/algorithms/prim.py`](src/algorithms/prim.py) | Implementasi manual algoritma Prim versi *lazy* memakai *adjacency list* dan `heapq` (`O(E log V)`). |
| [`src/algorithms/prim_array.py`](src/algorithms/prim_array.py) | Implementasi manual algoritma Prim berbasis larik `key` dengan pemindaian linear tanpa *heap* (`O(V²)`). |
| [`src/algorithms/kruskal.py`](src/algorithms/kruskal.py) | Implementasi manual algoritma Kruskal berbasis pengurutan *edge list*, *Disjoint Set Union*, dan penghentian dini saat `V - 1` sisi telah terpilih (`O(E log E)`). |
| [`src/algorithms/disjoint_set.py`](src/algorithms/disjoint_set.py) | Struktur data *Disjoint Set Union* (*Union-Find*) dengan optimasi *path compression* dan *union by rank*. |
| [`src/evaluation/benchmark.py`](src/evaluation/benchmark.py) | Mengumpulkan metadata perangkat uji, mengukur waktu eksekusi (`time.perf_counter`) dan memori puncak (`tracemalloc`), memverifikasi kesamaan bobot MST antarketiga algoritma, serta menulis keluaran CSV, JSON, dan tabel teks rapi. |
| [`src/evaluation/instrument.py`](src/evaluation/instrument.py) | Menghitung metrik struktural independen perangkat: jumlah operasi `push` dan ukuran maksimum *heap* pada Prim *lazy*, serta jumlah sisi terurut yang diperiksa Kruskal sebelum berhenti dini. |
| [`src/evaluation/visualizer.py`](src/evaluation/visualizer.py) | Menggambar peta perbandingan jaringan jalan OSM vs tata letak pipa MST (`peta_pipa_air_mst.png`) dan grafik skalabilitas 2x2 waktu serta memori (`benchmark_prim_vs_kruskal.png`). |

---

## Struktur Proyek

```text
water-pipeline-route/
├── README.md                                              # dokumentasi proyek ini
├── LITERATURE.md                                          # 21 referensi terverifikasi beserta DOI/URL dan ringkasan
├── main.py                                                # skrip utama CLI (studi kasus OSM + benchmark)
├── requirements.txt                                       # pustaka Python (osmnx, networkx, matplotlib)
├── .gitignore                                             # pengecualian cache OSMnx, __pycache__, venv
├── Artikel_Optimasi_Rute_Pipa_Air_Prim_Kruskal.pdf        # artikel ilmiah lengkap (PDF)
├── PPT - Tata Letak Pipa Air Bersih_ Prim _ Kruskal.pdf   # slide presentasi Kelompok 8 (PDF)
├── paper/
│   └── Artikel_Optimasi_Rute_Pipa_Air_Prim_Kruskal.docx   # naskah artikel (DOCX)
├── src/
│   ├── __init__.py
│   ├── algorithms/
│   │   ├── __init__.py
│   │   ├── prim.py                                        # Prim versi lazy Binary Min-Heap O(E log V)
│   │   ├── prim_array.py                                  # Prim versi larik O(V²)
│   │   ├── kruskal.py                                     # Kruskal dengan DSU O(E log E)
│   │   └── disjoint_set.py                                # Disjoint Set Union (path compression + union by rank)
│   ├── data/
│   │   ├── __init__.py
│   │   ├── osm_loader.py                                  # unduh dan bersihkan graf jalan OpenStreetMap
│   │   └── graph_gen.py                                   # pembangkit graf sintetis sparse dan dense
│   └── evaluation/
│       ├── __init__.py
│       ├── benchmark.py                                   # pengukuran waktu, memori, dan ekspor tabel
│       ├── instrument.py                                  # penghitung struktural heap Prim dan scan Kruskal
│       └── visualizer.py                                  # visualisasi peta MST dan grafik benchmark 2x2
└── results/
    ├── tables/
    │   ├── environment.json                               # spesifikasi perangkat uji
    │   ├── osm_case_study.csv                             # ringkasan 4 skenario studi kasus OSM
    │   └── benchmark_results.csv                          # hasil benchmark 10 graf sintetis (sparse dan dense)
    └── figures/
        ├── peta_pipa_air_mst.png                          # peta jaringan jalan OSM vs pipa MST (500 m, all)
        └── benchmark_prim_vs_kruskal.png                  # grafik waktu (median, min-maks) dan memori puncak
```

---

## Prasyarat Sistem

- **Python 3.8** atau versi lebih baru (diuji pada CPython 3.13.7 dan 3.14.7).
- **Koneksi internet aktif**, diperlukan saat pertama kali mengunduh data jaringan jalan dari server OpenStreetMap. OSMnx menyimpan *cache* hasil unduhan secara lokal di direktori `cache/` (diabaikan oleh `.gitignore`).
- **Pustaka Python:** `osmnx`, `networkx`, dan `matplotlib` (terdaftar di [`requirements.txt`](requirements.txt)).

> [!NOTE]
> Ketiga implementasi algoritma MST dan struktur data `DisjointSet` hanya memakai *standard library* Python (`heapq`). Jika ingin menjalankan uji skalabilitas graf sintetis tanpa koneksi internet (melewati unduhan OpenStreetMap), gunakan flag `--skip-osm`.

---

## Instalasi dan Cara Menjalankan

### Opsi 1: Menjalankan di Komputer Lokal (VS Code / Terminal)

1. Clone repository ini:
   ```bash
   git clone https://github.com/alfiannr234/water-pipeline-route.git
   cd water-pipeline-route
   ```

2. (Opsional) Buat dan aktifkan *virtual environment*:
   ```bash
   python -m venv venv
   # Untuk Windows:
   venv\Scripts\activate
   # Untuk macOS/Linux:
   source venv/bin/activate
   ```

3. Instal pustaka yang dibutuhkan:
   ```bash
   pip install -r requirements.txt
   # atau secara langsung:
   pip install osmnx networkx matplotlib
   ```

4. Jalankan skrip utama dari root repository:
   ```bash
   python main.py              # studi kasus OSM + benchmark skalabilitas (5 pengulangan)
   python main.py --repeats 10 # ubah jumlah pengulangan pengukuran waktu
   python main.py --skip-osm   # jalankan benchmark graf sintetis saja, tanpa internet
   ```

### Opsi 2: Menjalankan di Google Colab

1. Clone repository dan masuk ke direktorinya pada sel pertama:
   ```python
   !git clone https://github.com/alfiannr234/water-pipeline-route.git
   %cd water-pipeline-route
   ```

2. Instal pustaka yang dibutuhkan:
   ```python
   !pip install osmnx networkx matplotlib
   ```

3. Jalankan skrip pada sel berikutnya:
   ```python
   !python main.py              # studi kasus OSM + benchmark (5 pengulangan)
   !python main.py --repeats 10 # jumlah pengulangan lain
   !python main.py --skip-osm   # benchmark saja, tanpa internet
   ```

> [!WARNING]
> Menjalankan `python main.py` akan menimpa file di `results/tables/` dan `results/figures/`. Nilai waktu eksekusi (ms) dan memori puncak (KB) bergantung pada spesifikasi perangkat keras serta versi Python yang digunakan, sedangkan panjang MST, jumlah sisi, dan penghitung struktural pada graf sintetis (`seed = 42`) bersifat deterministik.

---

## Panduan Penggunaan

### Argumen Baris Perintah

| Argumen | Default | Keterangan |
|---|---|---|
| `--repeats N` | `5` | Jumlah pengulangan pengukuran waktu eksekusi per algoritma setelah 1 putaran pemanasan (*warm-up*). |
| `--skip-osm` | nonaktif | Melewati studi kasus OpenStreetMap dan hanya menjalankan benchmark graf sintetis *sparse* serta *dense*. |

Contoh keluaran konsol saat menjalankan `python main.py`:

```text
Perangkat uji: {'platform': 'Windows-11-10.0.26200-SP0', ..., 'python_version': '3.14.7', 'python_implementation': 'CPython'}
-> Spesifikasi perangkat disimpan ke 'results/tables/environment.json'
=== 1. STUDI KASUS: TATA LETAK PIPA MINIMUM BERBASIS OPENSTREETMAP ===
Mengunduh peta OpenStreetMap radius 300m (all) dari (-7.5561, 110.8565)...
  Skenario=300m (all), V=113, E=128, E/V=1.13, Loop_Dibuang=16, Total_Ruas_m=6684.42, MST_m=5297.48, Selisih_persen=20.75, ...
Mengunduh peta OpenStreetMap radius 500m (all) dari (-7.5561, 110.8565)...
  Skenario=500m (all), V=356, E=447, E/V=1.26, Loop_Dibuang=92, Total_Ruas_m=21376.14, MST_m=13358.49, Selisih_persen=37.51, ...
-> Visualisasi peta OSM disimpan ke 'results/figures/peta_pipa_air_mst.png'
...
=== 2. BENCHMARK SKALABILITAS (5 pengulangan, median [min-maks]) ===

Kategori: SPARSE GRAPH
V=200   E=300     | prim_heap: 0.140 ms (23 KB) | prim_array: 0.460 ms (27 KB) | kruskal: 0.160 ms (22 KB)
...
V=2000  E=3000    | prim_heap: 2.230 ms (224 KB) | prim_array: 39.610 ms (371 KB) | kruskal: 1.810 ms (221 KB)

Kategori: DENSE GRAPH
V=200   E=7960    | prim_heap: 1.990 ms (622 KB) | prim_array: 1.270 ms (27 KB) | kruskal: 1.270 ms (187 KB)
...
V=2000  E=799600  | prim_heap: 647.540 ms (62612 KB) | prim_array: 461.980 ms (371 KB) | kruskal: 230.970 ms (18741 KB)

-> Tabel hasil benchmark disimpan ke 'results/tables/benchmark_results.csv'
-> Grafik benchmark disimpan ke 'results/figures/benchmark_prim_vs_kruskal.png'
```

### Mengubah Lokasi Studi Kasus

Seluruh parameter lokasi dan skenario diatur pada bagian atas [`main.py`](main.py):

```python
KOORDINAT_PUSAT = (-7.5561, 110.8565)   # titik pusat area (latitude, longitude)
KOORDINAT_SUMBER = KOORDINAT_PUSAT      # ganti dengan lokasi pipa induk/reservoir jika diketahui
SKENARIO_OSM = [(300, "all"), (500, "all"), (1000, "all"), (500, "drive")]  # (radius m, network_type)
SKENARIO_PETA = (500, "all")            # skenario yang divisualisasikan sebagai Gambar 1
BIAYA_PER_METER = 45000                 # harga satuan ilustratif (Rp/m), bukan harga resmi
```

Panjang MST tidak bergantung pada simpul sumber; pilihan `KOORDINAT_SUMBER` hanya menentukan titik mulai penelusuran Prim dan lokasi penanda simpul sumber pada peta.

### Memakai Algoritma MST Secara Langsung (Python API)

Jalankan dari root repository untuk memanggil ketiga algoritma pada graf OpenStreetMap atau graf buatan sendiri:

```python
from src.data.osm_loader import load_osm_water_graph, nearest_node_index
from src.algorithms.prim import prim_mst
from src.algorithms.prim_array import prim_array_mst
from src.algorithms.kruskal import kruskal_mst

center = (-7.5561, 110.8565)
g_clean, idx_to_osm, edges, adj_list = load_osm_water_graph(center, radius_meter=500, network_type="all")
num_v = len(idx_to_osm)
start = nearest_node_index(g_clean, idx_to_osm, *center)

mst_ph, total_ph = prim_mst(num_v, adj_list, start=start)
mst_pa, total_pa = prim_array_mst(num_v, adj_list, start=start)
mst_kr, total_kr = kruskal_mst(num_v, edges)

print(f"V={num_v}, E={len(edges)}, sisi MST={len(mst_kr)}")
print(f"Prim heap : {total_ph:.2f} m")
print(f"Prim larik: {total_pa:.2f} m")
print(f"Kruskal   : {total_kr:.2f} m")
```

---

## Data dan Skenario Pengujian

### Data Studi Kasus OpenStreetMap

- **Sumber data:** OpenStreetMap (`© OpenStreetMap contributors`, lisensi [ODbL](https://opendatacommons.org/licenses/odbl/)), diunduh melalui `osmnx.graph_from_point`.
- **Lokasi studi:** kawasan permukiman padat di Kecamatan Jebres, Surakarta dengan titik pusat `(-7.5561, 110.8565)` di dekat kampus Universitas Sebelas Maret. Kawasan ini memiliki struktur jalan lingkungan yang rapat dan banyak membentuk *loop*, sekaligus memudahkan verifikasi lapangan. Pemilihan kawasan tidak didasarkan pada data kekurangan layanan Perumda sehingga hasilnya dibaca sebagai ilustrasi metode.

| Skenario | Radius (m) | Tipe Jaringan | Cakupan dan Tujuan Pengujian |
|---|---|---|---|
| 1 | 300 | `all` | Skala lingkungan kecil, seluruh jalan termasuk gang dan jalan setapak. |
| 2 (Utama) | 500 | `all` | Skala kawasan permukiman utama; divisualisasikan pada Gambar 1. |
| 3 | 1.000 | `all` | Skala lebih luas untuk mengamati kenaikan proporsi ruas penutup *loop*. |
| 4 | 500 | `drive` | Hanya jalan kendaraan; menguji dampak keluarnya gang dan jalan setapak terhadap cakupan simpul. |

### Data Graf Sintetis (Uji Skalabilitas)

Untuk menguji perilaku komputasi lintas ukuran dan kepadatan graf, [`src/data/graph_gen.py`](src/data/graph_gen.py) membangkitkan 10 graf tak berarah terhubung acak dengan bobot sisi seragam pada rentang `10` hingga `200` (`random.seed(42)`):

- **Sparse Graph:** `V ∈ {200, 500, 1.000, 1.500, 2.000}` dengan `E = 1,5V` (300 hingga 3.000 sisi), dipilih mendekati rasio `E/V` graf jalan OSM.
- **Dense Graph:** `V ∈ {200, 500, 1.000, 1.500, 2.000}` dengan `E = 40% × V(V - 1)/2` (7.960 hingga 799.600 sisi).

### Keluaran Program dan Skema File

Setelah eksekusi selesai, program menulis artefak berikut:

| File Keluaran | Isi dan Kegunaan |
|---|---|
| [`results/tables/environment.json`](results/tables/environment.json) | Spesifikasi perangkat uji (OS, prosesor, jumlah CPU logis, RAM, versi dan implementasi Python). |
| [`results/tables/osm_case_study.csv`](results/tables/osm_case_study.csv) | Satu baris per skenario OSM: `V`, `E`, rasio `E/V`, jumlah sisi penutup *loop* yang dibuang (`E - V + 1`), total panjang ruas kandidat vs panjang MST, selisih persentase, biaya ilustratif, serta waktu median dan memori puncak ketiga algoritma. Saat `main.py` dijalankan penuh, turut dihasilkan versi tabel teks rata kolom di `results/tables/osm_case_study_rapi.txt`. |
| [`results/tables/benchmark_results.csv`](results/tables/benchmark_results.csv) | Hasil 10 graf sintetis (pemisah `;`): `Graph_Type`, `Vertices_V`, `Edges_E`, `Repeats`, waktu `median`/`min`/`max` (ms) dan `peak_kb` untuk masing-masing algoritma, ditambah penghitung struktural `prim_pushes`, `prim_max_heap`, dan `kruskal_edges_scanned`. |
| [`results/figures/peta_pipa_air_mst.png`](results/figures/peta_pipa_air_mst.png) | Peta dua panel jaringan jalan kandidat OSM vs tata letak pipa MST untuk skenario radius 500 m (`all`), resolusi 300 dpi. |
| [`results/figures/benchmark_prim_vs_kruskal.png`](results/figures/benchmark_prim_vs_kruskal.png) | Grafik 2x2 waktu eksekusi (median dengan batang galat min-maks) dan memori puncak pada graf *sparse* dan *dense*, resolusi 300 dpi. |

---

## Hasil Eksperimen

Angka pada tabel dan gambar di bawah bersumber langsung dari rekaman eksekusi terakhir di [`results/tables/environment.json`](results/tables/environment.json) (`Windows 11`, prosesor `AMD64 Family 25 Model 97 Stepping 2` dengan 32 CPU logis, CPython `3.14.7`; 1 putaran pemanasan dan 5 pengulangan pengukuran waktu). Pada [`Artikel_Optimasi_Rute_Pipa_Air_Prim_Kruskal.pdf`](Artikel_Optimasi_Rute_Pipa_Air_Prim_Kruskal.pdf) dan slide presentasi, pengujian dijalankan sebelumnya pada laptop Intel64 8 CPU logis dengan CPython `3.13.7`, sehingga nilai waktu absolut (ms) dan sedikit alokasi memori berbeda antarperangkat, sementara seluruh metrik deterministik dan peringkat antarketiga algoritma tetap konsisten.

### Peta Jaringan Jalan dan Tata Letak Pipa MST

<div align="center">
<img src="results/figures/peta_pipa_air_mst.png" alt="Peta jaringan jalan OSM dan tata letak pipa MST radius 500 m di Jebres, Surakarta" width="850">
<br><em>Gambar 1. Jaringan jalan OpenStreetMap sebagai kandidat jalur pipa (kiri, V = 356, E = 447, total 21.376,1 m) dan tata letak pipa MST (kanan, E = 355, total 13.358,5 m) pada skenario utama radius 500 m (all).</em>
</div>

### Ringkasan Studi Kasus OSM (4 Skenario)

Sumber data: [`results/tables/osm_case_study.csv`](results/tables/osm_case_study.csv).

| Skenario | V | E | E/V | Ruas Loop Dibuang | Total Ruas (m) | MST (m) | Selisih | Biaya Ilustratif MST (Rp) |
|---|---|---|---|---|---|---|---|---|
| 300 m (`all`) | 113 | 128 | 1,13 | 16 | 6.684,42 | 5.297,48 | 20,75% | 238.386.402 |
| **500 m (`all`)** | **356** | **447** | **1,26** | **92** | **21.376,14** | **13.358,49** | **37,51%** | **601.132.127** |
| 1.000 m (`all`) | 1.501 | 1.958 | 1,30 | 458 | 91.810,03 | 53.119,12 | 42,14% | 2.390.360.273 |
| 500 m (`drive`) | 173 | 217 | 1,25 | 45 | 9.919,11 | 6.228,28 | 37,21% | 280.272.691 |

Perbandingan waktu eksekusi median (ms) dan memori puncak (KB) ketiga algoritma pada empat skenario OSM:

| Skenario | Prim Heap (ms / KB) | Prim Larik (ms / KB) | Kruskal (ms / KB) |
|---|---|---|---|
| 300 m (`all`) | 0,073 / 10,18 | 0,210 / 19,34 | 0,111 / 12,44 |
| 500 m (`all`) | 0,259 / 31,73 | 1,502 / 69,48 | 0,271 / 41,01 |
| 1.000 m (`all`) | 1,148 / 131,92 | 30,162 / 308,91 | 1,130 / 165,15 |
| 500 m (`drive`) | 0,116 / 15,45 | 0,390 / 24,84 | 0,140 / 18,46 |

Catatan interpretasi studi kasus:
- Selisih 37,51% pada skenario utama bukan penghematan biaya terhadap desain jaringan nyata. Karena setiap *tree* dengan `V` simpul tepat memiliki `V - 1` sisi, MST wajib membuang `E - V + 1 = 92` ruas penutup *loop*. Angka 13.358,49 m (sekitar Rp601,1 juta dengan asumsi ilustratif Rp45.000/m) adalah batas bawah panjang pipa untuk menjangkau 356 persimpangan.
- Kenaikan persentase selisih dari 20,75% (300 m) menjadi 37,51% (500 m) dan 42,14% (1.000 m) mengikuti naiknya proporsi ruas penutup *loop* terhadap total ruas, yaitu 12,5%, 20,6%, dan 23,4%.
- Pada radius 500 m, tipe jaringan `drive` hanya mencakup 173 simpul (kurang dari separuh 356 simpul pada tipe `all`) karena persimpangan di jalan setapak dan gang tidak ikut termodelkan.

### Skalabilitas Waktu Eksekusi dan Memori Puncak

<div align="center">
<img src="results/figures/benchmark_prim_vs_kruskal.png" alt="Grafik waktu eksekusi dan memori puncak tiga algoritma MST pada graf sparse dan dense" width="850">
<br><em>Gambar 2. Waktu eksekusi median beserta rentang min-maks (atas) dan memori puncak (bawah) untuk Prim heap, Prim larik, dan Kruskal pada graf sparse dan dense.</em>
</div>

Sumber data: [`results/tables/benchmark_results.csv`](results/tables/benchmark_results.csv) (5 pengulangan, urutan algoritma diacak setiap putaran).

| Graf | V | E | Prim Heap ms [min, maks] | Prim Larik ms [min, maks] | Kruskal ms [min, maks] | Memori Prim Heap (KB) | Memori Prim Larik (KB) | Memori Kruskal (KB) |
|---|---|---|---|---|---|---|---|---|
| Sparse | 200 | 300 | **0,14** [0,13, 0,15] | 0,46 [0,44, 0,53] | 0,16 [0,15, 0,17] | 22,66 | 27,38 | **21,81** |
| Sparse | 500 | 750 | **0,39** [0,37, 0,42] | 2,54 [2,44, 2,55] | **0,39** [0,38, 0,40] | **56,53** | 87,29 | 57,51 |
| Sparse | 1.000 | 1.500 | 0,93 [0,78, 1,24] | 9,12 [9,07, 9,49] | **0,80** [0,78, 0,87] | 112,74 | 150,41 | **112,36** |
| Sparse | 1.500 | 2.250 | 1,47 [1,23, 1,99] | 22,57 [22,44, 22,83] | **1,21** [1,17, 1,24] | 167,50 | 308,79 | **166,34** |
| Sparse | 2.000 | 3.000 | 2,23 [1,74, 3,58] | 39,61 [38,59, 48,24] | **1,81** [1,63, 3,79] | 224,16 | 370,76 | **220,91** |
| Dense | 200 | 7.960 | 1,99 [1,79, 2,73] | **1,27** [1,20, 2,23] | **1,27** [1,15, 1,56] | 622,19 | **27,38** | 186,65 |
| Dense | 500 | 49.900 | 26,82 [23,26, 38,49] | 19,57 [13,74, 26,27] | **8,09** [7,78, 8,63] | 3.877,29 | **87,29** | 1.169,68 |
| Dense | 1.000 | 199.800 | 142,23 [135,69, 157,39] | 101,33 [93,48, 109,93] | **42,17** [40,58, 42,94] | 15.585,08 | **150,41** | 4.682,91 |
| Dense | 1.500 | 449.700 | 353,59 [335,53, 372,81] | 246,21 [241,69, 256,16] | **107,29** [106,60, 114,33] | 35.154,27 | **308,79** | 10.539,95 |
| Dense | 2.000 | 799.600 | 647,54 [610,96, 655,52] | 461,98 [456,04, 473,35] | **230,97** [227,06, 236,54] | 62.611,59 | **370,76** | 18.740,77 |

### Penghitung Struktural Independen Perangkat

Metrik berikut dihasilkan oleh [`src/evaluation/instrument.py`](src/evaluation/instrument.py) dan bernilai sama di semua perangkat keras:

| Graf | V | E | Prim Push (`E + 1`) | Ukuran Maks Heap Prim | Rasio Maks Heap / E | Sisi Diperiksa Kruskal | Rasio Diperiksa / E |
|---|---|---|---|---|---|---|---|
| Sparse | 200 | 300 | 301 | 111 | 37,0% | 293 | 97,7% |
| Sparse | 500 | 750 | 751 | 314 | 41,9% | 727 | 96,9% |
| Sparse | 1.000 | 1.500 | 1.501 | 588 | 39,2% | 1.497 | 99,8% |
| Sparse | 1.500 | 2.250 | 2.251 | 881 | 39,2% | 2.244 | 99,7% |
| Sparse | 2.000 | 3.000 | 3.001 | 1.194 | 39,8% | 2.967 | 98,9% |
| Dense | 200 | 7.960 | 7.961 | 7.678 | 96,5% | 481 | 6,0% |
| Dense | 500 | 49.900 | 49.901 | 49.058 | 98,3% | 1.443 | 2,9% |
| Dense | 1.000 | 199.800 | 199.801 | 197.891 | 99,0% | 4.155 | 2,1% |
| Dense | 1.500 | 449.700 | 449.701 | 446.721 | 99,3% | 6.157 | 1,4% |
| Dense | 2.000 | 799.600 | 799.601 | 795.363 | 99,5% | 7.999 | 1,0% |

### Kesimpulan dan Panduan Memilih Algoritma

1. **Perencanaan berbasis jaringan jalan (*sparse*):** ketiga implementasi menghasilkan MST yang sama dalam hitungan milidetik; Prim *heap* maupun Kruskal sama-sama memadai, sedangkan Prim larik tumbuh kuadratik (`O(V²)`) sehingga paling lambat (39,61 ms vs 1,81 ms untuk Kruskal pada `V = 2.000`).
2. **Graf kandidat padat (*dense*):**
   - Utamakan waktu eksekusi: pilih **Kruskal**. Pengurutan `sorted()` (Timsort dalam bahasa C) ditambah *early stopping* (hanya memeriksa 1,0% sisi terurut pada `V = 2.000`) membuatnya tercepat di CPython, mengungguli Prim larik yang melakukan pemindaian di tingkat interpreter Python.
   - Utamakan efisiensi memori: pilih **Prim larik**. Kebutuhan ruangnya hanya `O(V)` sehingga memori puncaknya identik pada graf *sparse* maupun *dense* dengan `V` yang sama (370,76 KB pada `V = 2.000`, sekitar 51 kali lebih kecil dari Kruskal pada pengujian CPython 3.14.7 atau 53 kali pada pengujian CPython 3.13.7 di artikel).
   - Hindari **Prim *heap* versi *lazy*** pada graf padat karena ukuran *heap* membengkak hingga 99,5% dari `E` dengan alokasi objek *tuple* baru di setiap `push`, menjadikannya paling lambat dan paling boros memori.
3. **Kesiapan penerapan lapangan:** tata letak MST adalah batas bawah panjang pipa tahap awal dan harus dilengkapi analisis hidraulik (tekanan, debit, diameter pipa), redundansi *loop*, serta pemetaan lokasi pelanggan sebelum dipakai sebagai desain teknis.

---

## Detail Teknis

### Pemodelan dan Pembersihan Graf OSM

Graf mentah dari OSMnx berbentuk `MultiDiGraph` (berarah dan dapat memuat sisi paralel). [`load_osm_water_graph()`](src/data/osm_loader.py) membersihkannya dalam empat langkah:
1. Menghilangkan arah sisi sehingga menjadi graf tak berarah sederhana (`nx.Graph`).
2. Membuang seluruh *self-loop* (`u == v`).
3. Mempertahankan hanya sisi dengan panjang terkecil apabila terdapat lebih dari satu ruas paralel di antara dua simpul yang sama.
4. Mengambil komponen terhubung terbesar (*Largest Connected Component*) agar MST menjangkau seluruh simpul yang tersisa.

Pada graf bersih `G = (V, E)`, setiap simpul adalah persimpangan atau ujung ruas jalan, dan setiap sisi adalah ruas jalan dengan bobot berupa panjang ruas dalam meter.

### Asumsi dan Keterbatasan Model

- Simpul merepresentasikan persimpangan jalan pada OpenStreetMap, bukan posisi pelanggan; sambungan rumah dan gang yang belum terpetakan di OSM tidak masuk ke dalam model.
- Biaya hanya diwakili panjang pipa. Parameter hidraulik seperti kebutuhan air (*demand*), tekanan, debit, kehilangan energi (*head loss*), diameter, dan material pipa tidak dihitung. Harga satuan Rp45.000/m bersifat ilustratif; perencanaan resmi di Surakarta merujuk HSPK (Keputusan Wali Kota Surakarta Nomor 600.9/493 Tahun 2025).
- Struktur MST berbentuk *tree* tanpa jalur cadangan; kerusakan pada satu ruas memutus aliran ke seluruh cabang hilirnya.
- Simpul sumber ditetapkan sebagai simpul graf terdekat terhadap `KOORDINAT_SUMBER` (default titik pusat studi karena koordinat pipa induk nyata tidak tersedia).
- Perbandingan waktu eksekusi berlaku untuk implementasi CPython pada perangkat yang diuji dan dapat berbeda pada bahasa yang dikompilasi (seperti C++ atau Rust).

### Kompleksitas Teoretis

| Aspek | Prim Heap (lazy) | Prim Larik | Kruskal (DSU) |
|---|---|---|---|
| Representasi graf | *Adjacency list* | *Adjacency list* | *Edge list* |
| Struktur data utama | *Binary min-heap* (`heapq`) | Larik `key` | *Disjoint Set Union* |
| Kompleksitas waktu | `O(E log V)` | `O(V²)` | `O(E log E)` |
| Ruang tambahan | `O(E)` | `O(V)` | `O(V + E)` |
| Graf *sparse* (`E = O(V)`) | `O(V log V)` | `O(V²)` | `O(V log V)` |
| Graf *dense* (`E = Θ(V²)`) | `O(V² log V)` | `O(V²)` | `O(V² log V)` |

Pada Prim *heap* versi *lazy*, setiap sisi masuk ke *heap* paling banyak satu kali ketika ujung pertamanya dikunjungi (`pushes = E + 1`), sehingga menghasilkan `O(E)` operasi *push* dan *pop* dengan entri usang dilewati saat `heappop`. Pada Kruskal, kombinasi *path compression* dan *union by rank* memberi kompleksitas amortisasi `O(α(V))` per operasi `find`/`union`, sehingga biaya didominasi pengurutan `O(E log E)`.

### Metrik, Validasi Otomatis, dan Reprodusibilitas

- **Protokol pengukuran:** setiap graf diawali 1 putaran pemanasan per algoritma, dilanjutkan `repeats` putaran pengukuran waktu menggunakan `time.perf_counter()` setelah `gc.collect()`. Pada benchmark skalabilitas, urutan eksekusi ketiga algoritma diacak setiap putaran menggunakan RNG terpisah (`order_seed = 2026`). Pengukuran memori puncak dengan `tracemalloc` dijalankan pada pemanggilan terpisah agar *overhead*-nya tidak memengaruhi catatan waktu.
- **Validasi otomatis:** `main.py` dan `benchmark.py` menjalankan `assert abs(total - ref_total) < 1e-6` untuk memastikan Prim *heap*, Prim larik, dan Kruskal selalu menghasilkan total bobot MST yang identik pada seluruh skenario OSM maupun graf sintetis.
- **Reprodusibilitas:** `random.seed(42)` pada `main.py` menjamin 10 graf sintetis yang dibangkitkan selalu sama di setiap mesin, sehingga seluruh penghitung struktural dan panjang MST graf sintetis identik; hanya kolom waktu dan memori yang bergantung pada lingkungan eksekusi.

---

## Daftar Pustaka

Ringkasan isi dan status verifikasi DOI/tautan untuk seluruh 21 referensi tersedia pada [LITERATURE.md](LITERATURE.md).

[1] G. Boeing, "OSMnx: New methods for acquiring, constructing, analyzing, and visualizing complex street networks," *Computers, Environment and Urban Systems*, vol. 65, pp. 126-139, Sep. 2017. doi: [10.1016/j.compenvurbsys.2017.05.004](https://doi.org/10.1016/j.compenvurbsys.2017.05.004).

[2] T. H. Cormen, C. E. Leiserson, R. L. Rivest, and C. Stein, *Introduction to Algorithms*, 4th ed. Cambridge, MA, USA: MIT Press, 2022.

[3] S. Dasgupta, C. H. Papadimitriou, and U. V. Vazirani, *Algorithms*. New York, NY, USA: McGraw-Hill, 2008.

[4] M. L. Fredman and R. E. Tarjan, "Fibonacci heaps and their uses in improved network optimization algorithms," *Journal of the ACM*, vol. 34, no. 3, pp. 596-615, Jul. 1987. doi: [10.1145/28869.28874](https://doi.org/10.1145/28869.28874).

[5] R. L. Graham and P. Hell, "On the history of the minimum spanning tree problem," *Annals of the History of Computing*, vol. 7, no. 1, pp. 43-57, Jan. 1985. doi: [10.1109/MAHC.1985.10011](https://doi.org/10.1109/MAHC.1985.10011).

[6] A. A. Hagberg, D. A. Schult, and P. J. Swart, "Exploring network structure, dynamics, and function using NetworkX," in *Proc. 7th Python in Science Conf. (SciPy 2008)*, Pasadena, CA, USA, 2008, pp. 11-15. doi: [10.25080/TCWV9851](https://doi.org/10.25080/TCWV9851).

[7] M. Haklay, "How good is volunteered geographical information? A comparative study of OpenStreetMap and Ordnance Survey datasets," *Environment and Planning B: Planning and Design*, vol. 37, no. 4, pp. 682-703, 2010. doi: [10.1068/b35097](https://doi.org/10.1068/b35097).

[8] Kementerian Pekerjaan Umum, *Peraturan Menteri Pekerjaan Umum Nomor 6 Tahun 2026 tentang Kebijakan dan Strategi Nasional Penyelenggaraan Sistem Penyediaan Air Minum Tahun 2026-2030*, 2026.

[9] J. Kleinberg and É. Tardos, *Algorithm Design*. Boston, MA, USA: Pearson Education, 2006.

[10] Kontan.co.id, "Target akses air minum perpipaan 40,2%, Kementerian PU percepat pembangunan SPAM," 6 Agu. 2026.

[11] J. B. Kruskal, "On the shortest spanning subtree of a graph and the traveling salesman problem," *Proceedings of the American Mathematical Society*, vol. 7, no. 1, pp. 48-50, Feb. 1956. doi: [10.1090/S0002-9939-1956-0078686-7](https://doi.org/10.1090/S0002-9939-1956-0078686-7).

[12] U. Latifah and E. Sugiharti, "Penerapan algoritma Prim dan Kruskal pada jaringan distribusi air PDAM Tirta Moedal Cabang Semarang Utara," *UNNES Journal of Mathematics*, vol. 4, no. 1, pp. 47-57, 2015.

[13] M. M. Manik and C. Sormin, "Optimasi jaringan pipa PDAM Tirta Sanjung Buana di Perumahan Salasah Indah menggunakan algoritma Kruskal," *JISTech (Journal of Islamic Science and Technology)*, vol. 9, no. 2, pp. 249-257, Des. 2024. doi: [10.30829/jistech.v9i2.22728](https://doi.org/10.30829/jistech.v9i2.22728).

[14] W. I. D. Oktavia and T. Djumiarti, "Analisis kualitas pelayanan pada Perusahaan Umum Daerah (Perumda) Air Minum Toya Wening Kota Surakarta (Studi pengelolaan sumber air baku Sungai Bengawan Solo)," *Journal of Public Policy and Management Review*, vol. 14, no. 2, pp. 1423-1441, Apr. 2025. [OJS UNDIP](https://ejournal3.undip.ac.id/index.php/jppmr/article/view/50899).

[15] Pemerintah Kota Surakarta, *Peraturan Daerah Kota Surakarta Nomor 11 Tahun 2022 tentang Perusahaan Umum Daerah Air Minum Kota Surakarta*, 2022.

[16] Pemerintah Kota Surakarta, *Keputusan Wali Kota Surakarta Nomor 600.9/493 Tahun 2025 tentang Harga Satuan Dasar dan Analisis Harga Satuan Pekerjaan Tahun Anggaran 2026*, 2025.

[17] R. C. Prim, "Shortest connection networks and some generalizations," *The Bell System Technical Journal*, vol. 36, no. 6, pp. 1389-1401, Nov. 1957. doi: [10.1002/j.1538-7305.1957.tb01515.x](https://doi.org/10.1002/j.1538-7305.1957.tb01515.x).

[18] K. H. M. R. N. Senavirathna and C. K. Walgampaya, "Novel spanning-tree matrix approach to model and optimize large-scale, tree-shaped water distribution networks," *arXiv:2209.11993*, 2022. doi: [10.48550/arXiv.2209.11993](https://doi.org/10.48550/arXiv.2209.11993).

[19] A. P. Setyawan and Musthofa, "Penerapan algoritma Prim dan Kruskal dalam jaringan distribusi air bersih PAMDes Tirtosari Kalurahan Sendangsari," *Jurnal Kajian dan Terapan Matematika*, vol. 11, no. 1, pp. 1-13, 2025.

[20] R. E. Tarjan, "Efficiency of a good but not linear set union algorithm," *Journal of the ACM*, vol. 22, no. 2, pp. 215-225, Apr. 1975. doi: [10.1145/321879.321884](https://doi.org/10.1145/321879.321884).

[21] B. Young, "Analysis and optimisation of looped water distribution networks," *The ANZIAM Journal*, vol. 41, no. 4, pp. 508-526, Apr. 2000. doi: [10.1017/S0334270000011796](https://doi.org/10.1017/S0334270000011796).

Data peta jaringan jalan: © OpenStreetMap contributors, tersedia di bawah lisensi [ODbL](https://opendatacommons.org/licenses/odbl/).

---

<div align="center">
<sub>Kelompok 8 · Desain dan Analisis Algoritma · S1 Informatika · Universitas Sebelas Maret</sub>
</div>

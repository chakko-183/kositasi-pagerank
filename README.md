# PPW — SLR Studio (Ko-sitasi Jurnal) & WebRank Explorer (PageRank)

Paket deploy **Docker Compose** berisi dua aplikasi Streamlit terpisah yang dilayani bersama lewat **Nginx** pada **satu port publik (`9012`)**.

## Daftar Aplikasi

| Aplikasi | Folder | URL (via Nginx) | Deskripsi |
| --- | --- | --- | --- |
| **Portal Pemilih Aplikasi** | `portal/` | `/` | Halaman utama untuk memilih aplikasi |
| **SLR Studio · Ko-sitasi Jurnal** | `Kositasi_jurnal/` | `/kositasi/` | Dasbor SLR multi-label cyberbullying, ujaran kebencian & sarkasme (korpus Scopus, graf sitasi, ko-sitasi jurnal, relasi paper–paper, status PDF) |
| **WebRank Explorer · PageRank** | `pagerank/` | `/pagerank/` | Web crawler antarwebsite, visualisasi graph interaktif (PyVis), detail inlink/outlink, dan peringkat PageRank |

## Struktur Folder

```
ppw-kositasi-pagerank/
├── docker-compose.yml        # Menjalankan kositasi + pagerank + nginx (port 9012)
├── README.md
├── .gitignore
├── nginx/
│   └── nginx.conf            # Reverse proxy + WebSocket Streamlit
├── portal/
│   └── index.html            # Halaman portal di root (/)
├── Kositasi_jurnal/          # Aplikasi Streamlit Ko-sitasi Jurnal + data SLR/graf
│   ├── app.py
│   ├── dockerfile
│   ├── .dockerignore
│   ├── requirements.txt
│   ├── hasil_slr/
│   ├── hasil_graf/
│   └── pdf_slr/
└── pagerank/                 # Aplikasi Streamlit WebRank Explorer (PageRank)
    ├── app.py
    ├── crawl_pagerank.py
    ├── .streamlit/config.toml
    ├── Dockerfile
    ├── .dockerignore
    └── requirements.txt
```

## Menjalankan dengan Docker Compose

> Jika container lama `ko-sitasi` masih berjalan di port `9012`, hentikan dulu (`docker rm -f ko-sitasi`).

```bash
docker compose up -d --build
```

Lalu buka di browser:
- Portal → http://localhost:9012/
- Ko-sitasi Jurnal → http://localhost:9012/kositasi/
- PageRank → http://localhost:9012/pagerank/

Untuk menghentikan:
```bash
docker compose down
```

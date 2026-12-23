# GezyBG — Kumpulan Animasi Background

Galeri mock animasi background halaman web. Buka `index.html`, klik kartu
untuk membuka mock-nya. Tiap mock satu berkas HTML mandiri.

| Berkas | Teknik | Beban |
|---|---|---|
| `gaya-gezylogin.html` | Split banner + partikel (gaya sso.pakgun.web.id) | Sedang |
| `aurora.html` | CSS blob blur melayang | Ringan |
| `gradient.html` | CSS gradient mengalir + shine | Ringan |
| `gelombang.html` | SVG gelombang berlapis | Ringan |
| `spotlight.html` | Grid + sorot kursor | Ringan |
| `partikel.html` | Canvas 2D jaringan partikel | Sedang |
| `bintang.html` | Canvas 2D bintang + bintang jatuh | Sedang |
| `lottie.html` | Lottie (lottie-web, JSON tertanam) | Sedang |
| `shader-cair.html` | WebGL shader gradient cair (fbm) | Berat |
| `shader-plasma.html` | WebGL shader plasma kontur | Berat |
| `three-3d.html` | Three.js bola partikel 3D | Berat |
| `fraktal.html` | WebGL raymarching fraktal Mandelbulb | Berat |

Catatan: `three-3d.html` dan `lottie.html` memuat library dari CDN cdnjs;
sisanya tanpa dependensi. Semua mock menghormati `prefers-reduced-motion`
dan berhenti saat tab tersembunyi.

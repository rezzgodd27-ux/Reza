<!DOCTYPE html>
<html lang="id">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.5/font/bootstrap-icons.min.css">

    <title>https://godcoffe-mojokerto.com.id</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark fixed-top">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">GOOD CAFFE</a>
            <button title="button" class="navbar-toggler" type="button" data-bs-toggle="collapse"
                data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item"><a class="nav-link active" href="#home">Home</a></li>
                    <li class="nav-item"><a class="nav-link" href="#menu">Menu</a></li>
                    <li class="nav-item"><a class="nav-link" href="#layanan">Layanan</a></li>
                    <li class="nav-item"><a class="nav-link" href="#Reversi">Reversi</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Banner -->
    <section id="home" class="banner d-flex align-items-center">
        <div class="container text-center text-white">
            <h1 class="display-4 fw-bold text-white">Selamat Datang di GODD COFFE</h1>
            <p class="lead text-white">Temukan Coffe Faforit Anda</p>

            <div class="input-group w-50 mx-auto mt-4">
                <select class="form-select" title="form">
                    <option selected>Pilih Varian</option>
                    <option> Es kopi susu gula aren</option>
                    <option>Dalgona Coffe</option>
                    <option>Affogato</option>
                    <option>Avocado Coffe</option>
                </select>
                <button class="btn btn-red">Cari</button>
            </div>
        </div>
    </section>


    <!-- Promo Section -->
    <section id="menu" class="container py-5">
        <h2 class="text-center fw-bold mb-4">Menu favorit</h2>
        <div class="row g-4 justify-content-center">

            <div class="col-md-3">
                <div class="card h-100 shadow">
                    <img src="c:\Libraries\Downloads\gula aren.jpg"
                        alt="es susu gula aren">
                    <div class="card-body">
                        <h5 class="card-title">Es kopi susu gula aren</h5>
                        <p class="card-text">rasanya coffenya nikmat sekali terbuat dari gula aren pilihan.</p>
                        <h4 class="card-text text-warning">Rp, 15.000</h4>
                        <a href="#" class="btn btn-red">Pesan</a>
                    </div>
                </div>
            </div>

            <div class="col-md-3">
                <div class="card h-100 shadow">
                    <img src="c:\Libraries\Downloads\sddefault.jpg"
                        class="card-img-top square-img" alt="dalgona">
                    <div class="card-body">
                        <h5 class="card-title">Dalgona Coffe</h5>
                        <p class="card-text">rasanya nikmat sekali.</p>
                        <h4 class="card-text text-warning">Rp, 12.000</h4>
                        <a href="#" class="btn btn-red">Pesan</a>
                    </div>
                </div>
            </div>

            <div class="col-md-3">
                <div class="card h-100 shadow">
                    <img src="c:\Libraries\Downloads\affogato.jpg"
                        class="card-img-top square-img" alt="Cake">
                    <div class="card-body">
                        <h5 class="card-title">Affogato</h5>
                        <p class="card-text">rasanya nikmat bangett .</p>
                        <h4 class="card-text text-warning">Rp, 14.000</h4>
                        <a href="#pesan" class="btn btn-red">Pesan</a>
                    </div>
                </div>
            </div>

            <div class="col-md-3">
                <div class="card h-100 shadow">
                    <img src="c:\Libraries\Downloads\images (1).jpg"
                        alt="roti bakar">
                    <div class="card-body">
                        <h5 class="card-title">Avocado coffe</h5>
                        <p class="card-text">Cocok untuk dinikmati bersama teman teman lainya</p>
                        <h4 class="card-text text-warning">Rp, 18.500</h4>
                        <a href="#" class="btn btn-red">Pesan</a>
                    </div>
                </div>
            </div>


        </div>
    </section>

    <!-- Service Section -->
    <section id="layanan" class="service-section py-5">
        <div class="container">
            <h2 class="text-center fw-bold mb-5">Layanan Kami</h2>

            <div class="row g-4 text-center">

                <div class="col-md-4">
                    <div class="service-card p-4 h-100 shadow-sm">
                        <div class="icon-service mx-auto mb-3">
                            🍰
                        </div>
                        <h5 class="fw-bold">Kue Custom</h5>
                        <p class="text-muted">
                            Pesan kue sesuai desain dan tema favoritmu untuk momen spesial.
                        </p>
                    </div>
                </div>

                <div class="col-md-4">
                    <div class="service-card p-4 h-100 shadow-sm">
                        <div class="icon-service mx-auto mb-3">
                            🚚
                        </div>
                        <h5 class="fw-bold">Pengantaran Cepat</h5>
                        <p class="text-muted">
                            Layanan antar cepat dan aman langsung ke rumahmu.
                        </p>
                    </div>
                </div>

                <div class="col-md-4">
                    <div class="service-card p-4 h-100 shadow-sm">
                        <div class="icon-service mx-auto mb-3">
                            🥐
                        </div>
                        <h5 class="fw-bold">Bahan Premium</h5>
                        <p class="text-muted">
                            Menggunakan bahan berkualitas tinggi dan halal.
                        </p>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- REVIEW SECTION -->
    <section class="review-section py-5 testimony">
        <div class="container">
            <h2 class="text-center text-light fw-bold">Apa Kata Customer</h2>
            <p class="text-center text-light mb-5">Kepuasan pelanggan adalah prioritas kami</p>

            <div class="row g-4">

                <!-- 6 Review Card -->
                <div class="col-md-4">
                    <div class="review-card">
                        <div class="quote">“</div>
                        <h5>Makanannya enak anak</h5>
                        <h6 class="author">- Puji Mardila Wati</h6>
                        <div class="stars">★★★★★</div>
                        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
                    </div>
                </div>

                <div class="col-md-4">
                    <div class="review-card">
                        <div class="quote">“</div>
                        <h5>Minumannya segar</h5>
                        <h6 class="author">- Sasa 2008</h6>
                        <div class="stars">★★★★★</div>
                        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
                    </div>
                </div>

                <div class="col-md-4">
                    <div class="review-card">
                        <div class="quote">“</div>
                        <h5>Pelayanannya bagus</h5>
                        <h6 class="author">- Kezia Teslina</h6>
                        <div class="stars">★★★★</div>
                        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
                    </div>
                </div>

                <div class="col-md-4">
                    <div class="review-card">
                        <div class="quote">“</div>
                        <h5>Delivery cepat</h5>
                        <h6 class="author">- Power Ranger Merah</h6>
                        <div class="stars">★★★★</div>
                        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
                    </div>
                </div>

                <div class="col-md-4">
                    <div class="review-card">
                        <div class="quote">“</div>
                        <h5>Tempatnya bersih</h5>
                        <h6 class="author">- Satria Baju Hitam</h6>
                        <div class="stars">★★★★</div>
                        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
                    </div>
                </div>

                <div class="col-md-4">
                    <div class="review-card">
                        <div class="quote">“</div>
                        <h5>Take away gak pake lama</h5>
                        <h6 class="author">- Cantik Inggris</h6>
                        <div class="stars">★★★★</div>
                        <p>Lorem, ipsum dolor sit amet consectetur adipisicing elit.</p>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <div class="container-fluid d-flex justify-content-center align-items-center py-5" id="pesan">
        <div class="container">
            <h2 class="text-center">Reservasi</h2>
            <p class="text-center">Jangan sampai kehabisan tempat. Reservasi sekarang !!!</p>

            <form>
                <div class="form-group">
                    <label>Nama</label>
                    <input type="text" placeholder="Nama">
                </div>

                <div class="form-group">
                    <label>No. Kontak</label>
                    <input type="text" placeholder="No. Kontak">
                </div>

                <div class="form-group">
                    <label>Jumlah Meja</label>
                    <input type="number" placeholder="Jumlah Meja">
                </div>

                <button type="submit" class="btn-reservasi">Reservasi</button>
            </form>
        </div>
    </div>


    <!-- Section subscribe -->
    <div class="container-fluid  py-5 footer">
        <div class="container">
            <h5 class="text-center text-light display-6 py-5">Temui Kami</h5>
            <div class="justify-content-center d-flex mb-5" style="gap: 70px;">
                <a href="https://facebook.com/username" target="_blank" class="social-icon">
                    <i class="bi bi-facebook"></i>
                </a>
                <a href="https://instagram.com/username" target="_blank" class="social-icon">
                    <i class="bi bi-instagram"></i>
                </a>
                <a href="https://twitter.com/username" target="_blank" class="social-icon">
                    <i class="bi bi-twitter"></i>
                </a>
                <a href="https://youtube.com/@username" target="_blank" class="social-icon">
                    <i class="bi bi-youtube"></i>
                </a>
            </div>

            <h5 class="text-center text-light display-6 mb-1">Subscribe</h5>
            <p class="text-center mb-3" style="color: rgba(255, 255, 255, 0.6); font-size: 0.95rem;">Dapatkan update
                terbaru dari kami</p>

            <div class="row justify-content-center">
                <div class="col-md-6">
                    <div class="input-group mb-5">
                        <input type="email" class="form-control" placeholder="Ketikan Email">
                        <button class="btn btn-red text-light" type="button">Subscribe</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Section footer -->
    <footer class="bg-dark text-light py-5" id="footer">
        <div class="container">
            <div class="row text-center text-md-start">
                <div class="col-md-4 mb-3 mb-md-0">
                    <h5 class="fw-bold mb-3">CGV Cinemas</h5>
                    <p class="text-light small">Tempat buat menonton film yang menyenangkan</p>
                </div>
                <div class="col-md-4 mb-3 mb-md-0">
                    <h5 class="fw-bold mb-3">Navigasi</h5>
                    <ul class="list-unstyled">
                        <li><a href="#" class="text-light text-decoration-none">Beranda</a></li>
                        <li><a href="#" class="text-light text-decoration-none">Produk</a></li>
                        <li><a href="#" class="text-light text-decoration-none">Promo</a></li>
                        <li><a href="#" class="text-light text-decoration-none">Reservasi</a></li>
                    </ul>
                </div>
                <div class="col-md-4">
                    <h5 class="fw-bold mb-3">Kontak</h5>
                    <ul class="list-unstyled text-light small">
                        <li class="mb-1"><i class="bi bi-geo-alt-fill me-2"></i> Jl. Raya Cinemas No. 123, Jakarta</li>
                        <li class="mb-1"><i class="bi bi-telephone-fill me-2"></i> +62 812 3456 7890</li>
                        <li class="mb-1"><i class="bi bi-envelope-fill me-2"></i> info@cinemas.com</li>
                    </ul>
                </div>
            </div>
            <nav aria-label="Page navigation example">
                <ul class="pagination">
                    <li class="page-item"><a class="page-link" href="#">Previous</a></li>
                    <li class="page-item"><a class="page-link" href:storage>1</a></li>
                    <li class="page-item"><a class="page-link" href="#">2</a></li>
                    <li class="page-item"><a class="page-link" href="#">3</a></li>
                    <li class="page-item"><a class="page-link" href="#">Next</a></li>
                </ul>
            </nav>
            <hr class="border-secondary mt-4 mb-3">
            <p class="text-center text-light small mb-0">
                &copy; 2026 Cinemas. All rights reserved.
            </p>
        </div>
    </footer>




    <!-- Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>

</html>

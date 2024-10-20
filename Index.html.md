<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EdilPro - Ristrutturazioni e Servizi Chiavi in Mano</title>
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- Font Awesome per le icone -->
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <!-- Custom CSS -->
    <style>
        body {
            padding-top: 56px;
            font-family: 'Roboto', sans-serif;
            line-height: 1.6;
            background-color: #f5f5f5;
            color: #333;
        }
        .navbar {
            background-color: #333;
        }
        .navbar-brand, .nav-link {
            color: #ff6600 !important;
        }
        .nav-link:hover {
            color: #ffa366 !important;
        }
        .hero {
            background: url('images/casaaa.jpg') no-repeat center center;
            background-size: cover;
            color: #ffffff;
            height: 100vh;
            display: flex;
            align-items: center;
            text-align: center;
        }
        .hero-overlay {
            background-color: rgba(0, 0, 0, 0.6);
            padding: 50px;
            border-radius: 10px;
            color: #fff;
        }
        .section {
            padding: 60px 0;
        }
        .card {
            background: #ffffff;
            color: #333;
            border: none;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            position: relative;
        }
        .card:hover {
            transform: scale(1.05);
            box-shadow: 0 6px 20px rgba(255, 102, 0, 0.4);
        }
        .btn-primary {
            background-color: #ff6600;
            border: none;
        }
        .btn-primary:hover {
            background-color: #e65c00;
        }
        .service-card {
            border: none;
            text-align: center;
            background-color: #f9f9f9;
            transition: all 0.3s;
        }
        .service-card:hover {
            background-color: #ffedcc;
            transform: translateY(-10px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
        }
        .service-icon {
            font-size: 3rem;
            color: #ff6600;
            margin-bottom: 20px;
        }
        .footer {
            background: #333;
            color: #ffffff;
            padding: 20px 0;
        }
        .footer a {
            color: #ff6600;
            text-decoration: none;
        }
        .footer a:hover {
            color: #ffa366;
        }
        .review-slider .review {
            padding: 20px;
            background: #f9f9f9;
            margin: 15px;
            border-radius: 5px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
        }
    </style>
    <!-- Animate.css for animations -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css">
</head>
<body>

<!-- Navbar -->
<nav class="navbar navbar-expand-lg navbar-dark">
    <div class="container">
        <a class="navbar-brand" href="#">
            <img src="./azienda-high-res.jpg" alt="EdilPro Logo" width="40" height="40" class="d-inline-block align-text-top">
            EdilPro
        </a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav"
                aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
            <ul class="navbar-nav ms-auto">
                <li class="nav-item"><a class="nav-link" href="#chi-siamo">Chi Siamo</a></li>
                <li class="nav-item"><a class="nav-link" href="#servizi">Servizi</a></li>
                <li class="nav-item"><a class="nav-link" href="#lavori">I Nostri Lavori</a></li>
                <li class="nav-item"><a class="nav-link" href="#preventivo">Richiedi un Preventivo</a></li>
                <li class="nav-item"><a class="nav-link" href="#recensioni">Recensioni</a></li>
                <li class="nav-item"><a class="nav-link" href="#contatti">Contatti</a></li>
            </ul>
        </div>
    </div>
</nav>

<!-- Hero Section -->
<section class="hero d-flex align-items-center">
    <div class="hero-overlay container">
        <h1 class="display-4 animate__animated animate__fadeInDown">Benvenuti su EdilPro</h1>
        <p class="lead animate__animated animate__fadeInUp">Ristrutturazioni e Servizi Chiavi in Mano a Gazzada Schianno</p>
        <a href="#preventivo" class="btn btn-primary btn-dynamic mt-3 animate__animated animate__zoomIn">Richiedi un Preventivo</a>
    </div>
</section>

<!-- Chi Siamo -->
<section id="chi-siamo" class="section">
    <div class="container">
        <h2 class="mb-4 text-center">Chi Siamo</h2>
        <div class="row">
            <div class="col-md-6">
                <p>EdilPro è un'azienda fondata da Omar Douhabi, specializzata in ristrutturazioni e servizi "chiavi in mano". Offriamo soluzioni complete per elettricità, idraulica, muratura e molto altro.</p>
                <ul>
                    <li>Professionalità e competenza</li>
                    <li>Soluzioni personalizzate per ogni esigenza</li>
                </ul>
            </div>
            <div class="col-md-6 text-center">
                <div class="service-icon mb-4">
                    <i class="fas fa-water fa-5x"></i>
                </div>
                <p>Abbiamo esperienza nel fornire servizi idraulici completi, garantendo la massima qualità e soddisfazione per ogni progetto.</p>
            </div>
        </div>
    </div>
</section>

<!-- Servizi -->
<section id="servizi" class="section bg-light">
    <div class="container">
        <h2 class="mb-5 text-center">I Nostri Servizi</h2>
        <div class="row">
            <div class="col-md-4 mb-4 d-flex align-items-stretch">
                <div class="service-card p-4" onmouseover="apriFinestraPopupLavori(this)" onmouseout="chiudiFinestraPopupLavori()">
                    <div class="service-icon mb-4">
                        <i class="fas fa-bolt fa-3x"></i>
                    </div>
                    <h5>Elettricità</h5>
                    <p>Installazione e manutenzione di impianti elettrici per abitazioni e aziende.</p>
                </div>
            </div>
            <div class="col-md-4 mb-4 d-flex align-items-stretch">
                <div class="service-card p-4" onmouseover="apriFinestraPopupLavori(this)" onmouseout="chiudiFinestraPopupLavori()">
                    <div class="service-icon mb-4">
                        <i class="fas fa-water fa-3x"></i>
                    </div>
                    <h5>Idraulica</h5>
                    <p>Servizi idraulici completi, dalla riparazione alle nuove installazioni.</p>
                </div>
            </div>
            <div class="col-md-4 mb-4 d-flex align-items-stretch">
                <div class="service-card p-4" onmouseover="apriFinestraPopupLavori(this)" onmouseout="chiudiFinestraPopupLavori()">
                    <div class="service-icon mb-4">
                        <i class="fas fa-tools fa-3x"></i>
                    </div>
                    <h5>Muratura</h5>
                    <p>Opere murarie e ristrutturazioni complete per trasformare la tua casa.</p>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- Recensioni -->
<section id="recensioni" class="section">
    <div class="container">
        <h2 class="mb-4 text-center">Recensioni dei Clienti</h2>
        <div id="reviewCarousel" class="carousel slide" data-bs-ride="carousel">
            <div class="carousel-inner">
                <div class="carousel-item active">
                    <div class="review-slider">
                        <div class="review">
                            <p>"EdilPro ha fatto un lavoro fantastico ristrutturando il nostro bagno. Consigliatissimi!" - Maria Rossi</p>
                        </div>
                    </div>
                </div>
                <div class="carousel-item">
                    <div class="review-slider">
                        <div class="review">
                            <p>"Servizio professionale e veloce. Gli impianti elettrici sono perfetti!" - Luca Bianchi</p>
                        </div>
                    </div>
                </div>
                <div class="carousel-item">
                    <div class="review-slider">
                        <div class="review">
                            <p>"Ottima esperienza, il team è stato molto disponibile e competente." - Giulia Verdi</p>
                        </div>
                    </div>
                </div>
            </div>
            <button class="carousel-control-prev" type="button" data-bs-target="#reviewCarousel" data-bs-slide="prev">
                <span class="carousel-control-prev-icon" aria-hidden="true"></span>
                <span class="visually-hidden">Previous</span>
            </button>
            <button class="carousel-control-next" type="button" data-bs-target="#reviewCarousel" data-bs-slide="next">
                <span class="carousel-control-next-icon" aria-hidden="true"></span>
                <span class="visually-hidden">Next</span>
            </button>
        </div>
        <div class="text-center mt-4">
            <a href="https://trustpilot.com/yourbusiness" class="btn btn-primary btn-dynamic" target="_blank">Leggi più recensioni su TrustPilot</a>
        </div>
    </div>
</section>

<!-- Richiedi un Preventivo -->
<section id="preventivo" class="section bg-light">
    <div class="container">
        <h2 class="mb-4 text-center">Richiedi un Preventivo</h2>
        <form action="https://formspree.io/f/yourformid" method="POST">
            <div class="mb-3">
                <label for="nome" class="form-label">Nome:</label>
                <input type="text" class="form-control" id="nome" name="nome" required>
            </div>
            <div class="mb-3">
                <label for="email" class="form-label">Email:</label>
                <input type="email" class="form-control" id="email" name="_replyto" required>
            </div>
            <div class="mb-3">
                <label for="servizio" class="form-label">Servizio Richiesto:</label>
                <select class="form-select" id="servizio" name="servizio">
                    <option value="elettricita">Elettricità</option>
                    <option value="idraulica">Idraulica</option>
                    <option value="muratura">Muratura</option>
                    <option value="ristrutturazione">Ristrutturazione</option>
                    <option value="altro">Altro</option>
                </select>
            </div>
            <div class="mb-3">
                <label for="messaggio" class="form-label">Descrizione:</label>
                <textarea class="form-control" id="messaggio" name="messaggio" rows="5" required></textarea>
            </div>
            <div class="text-center">
                <button type="submit" class="btn btn-primary btn-dynamic">Invia</button>
            </div>
        </form>
    </div>
</section>

<!-- Contatti -->
<section id="contatti" class="section">
    <div class="container">
        <h2 class="mb-4 text-center">Contattaci</h2>
        <div class="row">
            <div class="col-md-6">
                <form action="https://formspree.io/f/yourformid" method="POST">
                    <div class="mb-3">
                        <label for="name" class="form-label">Nome:</label>
                        <input type="text" class="form-control" id="name" name="name" required>
                    </div>
                    <div class="mb-3">
                        <label for="email" class="form-label">Email:</label>
                        <input type="email" class="form-control" id="email" name="_replyto" required>
                    </div>
                    <div class="mb-3">
                        <label for="message" class="form-label">Messaggio:</label>
                        <textarea class="form-control" id="message" name="message" rows="5" required></textarea>
                    </div>
                    <div class="text-center">
                        <button type="submit" class="btn btn-primary btn-dynamic">Invia</button>
                    </div>
                </form>
            </div>
            <div class="col-md-6 text-center">
                <h5>Seguici sui social</h5>
                <a href="https://www.facebook.com/profile.php?id=61567072542001&sk=about" class="btn btn-primary btn-dynamic me-2 mb-2" target="_blank">
                    <i class="fab fa-facebook"></i> Facebook
                </a>
                <div class="mt-3">
                    <h6>Chiedi informazioni su WhatsApp</h6>
                    <a href="https://wa.me/393920806027" class="btn btn-success btn-dynamic me-2 mb-2" target="_blank">
                        <i class="fab fa-whatsapp"></i> WhatsApp
                    </a>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- Footer -->
<footer class="footer text-center">
    <div class="container">
        <p>&copy; 2024 EdilPro. Tutti i diritti riservati.</p>
        <p>Design by EdilPro</p>
    </div>
</footer>

<!-- Bootstrap JS e dipendenze (Popper.js) -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
<!-- Font Awesome JS -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/js/all.min.js"></script>
<!-- Modal Lavori -->
<div class="modal fade" id="modalLavori" tabindex="-1" aria-labelledby="modalLavoriLabel" aria-hidden="true">
    <div class="modal-dialog modal-lg">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title" id="modalLavoriLabel">Lavori Completati</h5>
                <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
            </div>
            <div class="modal-body" id="modalLavoriContent">
                <!-- Contenuto dinamico delle immagini dei lavori -->
            </div>
            <div class="modal-footer">
                <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Chiudi</button>
            </div>
        </div>
    </div>
</div>

<script>
    function apriFinestraLavori(servizio) {
        let immagini = {
            'elettricita': [
                'images/elettricita1.jpg',
                'images/elettricita2.jpg'
            ],
            'idraulica': [
                'images/idraulica1.jpg',
                'images/idraulica2.jpg'
            ],
            'muratura': [
                'images/muratura1.jpg',
                'images/muratura2.jpg'
            ]
        };

        let modalContent = document.getElementById('modalLavoriContent');
        modalContent.innerHTML = '';

        if (immagini[servizio]) {
            immagini[servizio].forEach(function(src) {
                let imgElement = document.createElement('img');
                imgElement.src = src;
                imgElement.className = 'img-fluid mb-3';
                imgElement.style.width = '100%';
                modalContent.appendChild(imgElement);
            });
        }

        let modal = new bootstrap.Modal(document.getElementById('modalLavori'));
        modal.show();
    }
</script>

<!-- Finestra Popup Lavori -->
<div id="popupLavori" class="position-fixed bg-white p-3 shadow-lg" style="display:none; position: absolute; top: 10%; left: 20%; z-index: 1050; width: 300px;">
    <div class="popup-header d-flex justify-content-between align-items-center">
        <h5 class="mb-0">Vedi Lavori</h5>
        <button type="button" class="btn-close" onclick="chiudiFinestraPopupLavori()"></button>
    </div>
    <div id="popupLavoriContent" class="mt-3">
        <!-- Contenuto dinamico delle immagini dei lavori -->
    </div>
    <div class="text-center mt-3">
        <button type="button" class="btn btn-secondary" onclick="chiudiFinestraPopupLavori()">Chiudi</button>
    </div>
</div>

<script>
    function apriFinestraPopupLavori(elemento) {
        let servizio = elemento.querySelector('h5') ? elemento.querySelector('h5').textContent.toLowerCase() : 'elettricità';
        let immagini = {
            'elettricità': [
                'images/elettricita1.jpg',
                'images/elettricita2.jpg'
            ],
            'idraulica': [
                'images/idraulica1.jpg',
                'images/idraulica2.jpg'
            ],
            'muratura': [
                'images/muratura1.jpg',
                'images/muratura2.jpg'
            ]
        };

        let popupContent = document.getElementById('popupLavoriContent');
        popupContent.innerHTML = '';

        if (immagini[servizio]) {
            immagini[servizio].forEach(function(src) {
                let imgElement = document.createElement('img');
                imgElement.src = src;
                imgElement.className = 'img-fluid mb-2';
                imgElement.style.width = '100%';
                popupContent.appendChild(imgElement);
            });
        }

        let popup = document.getElementById('popupLavori');
        popup.style.display = 'block';
    }

    function chiudiFinestraPopupLavori() {
        let popup = document.getElementById('popupLavori');
        popup.style.display = 'none';
    }
</script>

</body>
</html>

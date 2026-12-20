# -Web--1.-HTML-CSS-2.-Bootstrap-
<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IRON PEAK — Фітнес-центр та тренажерний зал</title>
    <!-- Підключення Bootstrap 5.3 CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- Підключення Bootstrap Icons -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css">
    <!-- Підключення шрифтів Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;800;900&display=swap" rel="stylesheet">
    <!-- Власні стилі -->
    <link rel="stylesheet" href="style.css">
</head>
<body data-bs-spy="scroll" data-bs-target="#mainNav" data-bs-offset="80">

    <!-- 1. Навігаційна панель -->
    <nav id="mainNav" class="navbar navbar-expand-lg navbar-dark bg-dark fixed-top shadow-sm">
        <div class="container">
            <a class="navbar-brand fw-black text-uppercase d-flex align-items-center" href="#">
                <i class="bi bi-lightning-charge-fill text-accent me-2 fs-3"></i>
                IRON <span class="text-accent ms-1">PEAK</span>
            </a>
            <button class="navbar-toggler border-0" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Перемкнути навігацію">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto align-items-lg-center fw-semibold">
                    <li class="nav-item"><a class="nav-link" href="#hero">Головна</a></li>
                    <li class="nav-item"><a class="nav-link" href="#workouts">Тренування</a></li>
                    <li class="nav-item"><a class="nav-link" href="#pricing">Абонементи</a></li>
                    <li class="nav-item"><a class="nav-link" href="#schedule">Розклад</a></li>
                    <li class="nav-item"><a class="nav-link" href="#trainers">Тренери</a></li>
                    <li class="nav-item"><a class="nav-link" href="#tour">Тур залом</a></li>
                    <li class="nav-item ms-lg-3 mt-2 mt-lg-0">
                        <a class="btn btn-accent rounded-pill px-4 fw-bold text-uppercase" href="#trial">Пробне заняття</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- 2. Динамічний Hero Section (Slideshow / Carousel) -->
    <header id="hero" class="carousel slide carousel-fade" data-bs-ride="carousel" data-bs-interval="5000">
        <div class="carousel-indicators">
            <button type="button" data-bs-target="#hero" data-bs-slide-to="0" class="active" aria-current="true" aria-label="Слайд 1"></button>
            <button type="button" data-bs-target="#hero" data-bs-slide-to="1" aria-label="Слайд 2"></button>
            <button type="button" data-bs-target="#hero" data-bs-slide-to="2" aria-label="Слайд 3"></button>
        </div>
        <div class="carousel-inner">
            <!-- Слайд 1 -->
            <div class="carousel-item active hero-slide" style="background-image: linear-gradient(rgba(15, 17, 21, 0.7), rgba(15, 17, 21, 0.6)), url('https://images.unsplash.com/photo-1534438327276-14e5300c3a48?auto=format&fit=crop&w=1920&q=80');">
                <div class="container h-100 d-flex align-items-center">
                    <div class="hero-content text-white col-lg-8">
                        <span class="badge bg-accent text-dark text-uppercase px-3 py-2 mb-3 fw-bold">Фітнес нового покоління</span>
                        <h1 class="display-2 fw-black text-uppercase mb-3">Переверши <span class="text-accent">свої межі</span></h1>
                        <p class="lead mb-4 text-light opacity-75">Сучасні тренажери преміум-класу, топові тренери та атмосфера, яка заряджає на результат з першого підходу.</p>
                        <div class="d-flex flex-wrap gap-3">
                            <a href="#trial" class="btn btn-accent btn-lg rounded-pill px-5 fw-bold text-uppercase">Записатись безкоштовно</a>
                            <a href="#workouts" class="btn btn-outline-light btn-lg rounded-pill px-4 fw-bold text-uppercase">Напрямки</a>
                        </div>
                    </div>
                </div>
            </div>
            <!-- Слайд 2 -->
            <div class="carousel-item hero-slide" style="background-image: linear-gradient(rgba(15, 17, 21, 0.7), rgba(15, 17, 21, 0.6)), url('https://images.unsplash.com/photo-1517836357463-d25dfeac3438?auto=format&fit=crop&w=1920&q=80');">
                <div class="container h-100 d-flex align-items-center">
                    <div class="hero-content text-white col-lg-8">
                        <span class="badge bg-accent text-dark text-uppercase px-3 py-2 mb-3 fw-bold">Кросфіт & Сила</span>
                        <h1 class="display-2 fw-black text-uppercase mb-3">Твоя сила — <span class="text-accent">твій вибір</span></h1>
                        <p class="lead mb-4 text-light opacity-75">Простора зона вільної ваги та функціонального тренінгу для справжніх чемпіонів і новачків.</p>
                        <a href="#pricing" class="btn btn-accent btn-lg rounded-pill px-5 fw-bold text-uppercase">Обрати абонемент</a>
                    </div>
                </div>
            </div>
            <!-- Слайд 3 -->
            <div class="carousel-item hero-slide" style="background-image: linear-gradient(rgba(15, 17, 21, 0.7), rgba(15, 17, 21, 0.6)), url('https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b?auto=format&fit=crop&w=1920&q=80');">
                <div class="container h-100 d-flex align-items-center">
                    <div class="hero-content text-white col-lg-8">
                        <span class="badge bg-accent text-dark text-uppercase px-3 py-2 mb-3 fw-bold">Персональний підхід</span>
                        <h1 class="display-2 fw-black text-uppercase mb-3">Результат з <span class="text-accent">професіоналами</span></h1>
                        <p class="lead mb-4 text-light opacity-75">Індивідуальна програма тренувань і харчування від сертифікованих майстрів спорту.</p>
                        <a href="#trainers" class="btn btn-accent btn-lg rounded-pill px-5 fw-bold text-uppercase">Наша команда</a>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <main>
        <!-- 3. Секція "Тренування" -->
        <section id="workouts" class="py-5 bg-dark text-white">
            <div class="container py-4">
                <div class="text-center mb-5">
                    <h6 class="text-accent text-uppercase fw-bold tracking-wide">Напрямки</h6>
                    <h2 class="display-5 fw-black text-uppercase">Наші тренування</h2>
                    <div class="section-line mx-auto mt-3"></div>
                </div>
                <div class="row g-4">
                    <!-- Картка 1 -->
                    <div class="col-md-6 col-lg-4">
                        <div class="card h-100 bg-dark-card text-white border-0 shadow workout-card">
                            <img src="https://images.unsplash.com/photo-1581009146145-b5ef050c2e1e?auto=format&fit=crop&w=800&q=80" class="card-img-top" alt="Тренажерний зал">
                            <div class="card-body p-4">
                                <div class="d-flex justify-content-between align-items-center mb-2">
                                    <span class="badge bg-accent text-dark">Сила</span>
                                    <small class="text-secondary"><i class="bi bi-clock me-1"></i>60-90 хв</small>
                                </div>
                                <h4 class="card-title fw-bold">Тренажерний зал</h4>
                                <p class="card-text text-secondary">Робота на сучасних тренажерах та з вільними вагами для набору м'язової маси і розвитку сили.</p>
                            </div>
                        </div>
                    </div>
                    <!-- Картка 2 -->
                    <div class="col-md-6 col-lg-4">
                        <div class="card h-100 bg-dark-card text-white border-0 shadow workout-card">
                            <img src="https://images.unsplash.com/photo-1518611012118-696072aa579a?auto=format&fit=crop&w=800&q=80" class="card-img-top" alt="Функціональний тренінг">
                            <div class="card-body p-4">
                                <div class="d-flex justify-content-between align-items-center mb-2">
                                    <span class="badge bg-warning text-dark">Витривалість</span>
                                    <small class="text-secondary"><i class="bi bi-clock me-1"></i>55 хв</small>
                                </div>
                                <h4 class="card-title fw-bold">Кросфіт & HIIT</h4>
                                <p class="card-text text-secondary">Високоінтенсивні інтервальні тренування для швидкого спалювання жиру та розвитку витривалості.</p>
                            </div>
                        </div>
                    </div>
                    <!-- Картка 3 -->
                    <div class="col-md-6 col-lg-4">
                        <div class="card h-100 bg-dark-card text-white border-0 shadow workout-card">
                            <img src="https://images.unsplash.com/photo-1544367567-0f2fcb009e0b?auto=format&fit=crop&w=800&q=80" class="card-img-top" alt="Йога та стретчинг">
                            <div class="card-body p-4">
                                <div class="d-flex justify-content-between align-items-center mb-2">
                                    <span class="badge bg-info text-dark">Баланс</span>
                                    <small class="text-secondary"><i class="bi bi-clock me-1"></i>60 хв</small>
                                </div>
                                <h4 class="card-title fw-bold">Йога & Стретчинг</h4>
                                <p class="card-text text-secondary">Покращення гнучкості, зняття стресу та зміцнення м'язів-стабілізаторів після важкого дня.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 4. Абонементи та ціни (Pricing Table) -->
        <section id="pricing" class="py-5 bg-black text-white">
            <div class="container py-4">
                <div class="text-center mb-5">
                    <h6 class="text-accent text-uppercase fw-bold">Тарифи</h6>
                    <h2 class="display-5 fw-black text-uppercase">Абонементи та ціни</h2>
                    <div class="section-line mx-auto mt-3"></div>
                </div>
                <div class="row g-4 align-items-center">
                    <!-- Тариф 1 -->
                    <div class="col-lg-4">
                        <div class="card bg-dark-card text-white border border-secondary p-4 rounded-4 h-100 pricing-card">
                            <div class="card-body text-center">
                                <h5 class="text-uppercase fw-bold text-secondary mb-3">Базовий</h5>
                                <div class="display-4 fw-black mb-1">890 <span class="fs-5 fw-normal">грн/міс</span></div>
                                <p class="text-secondary small mb-4">Доступ з 07:00 до 17:00</p>
                                <ul class="list-unstyled text-start mb-4">
                                    <li class="mb-2"><i class="bi bi-check-circle-fill text-accent me-2"></i>Тренажерний зал та кардіо</li>
                                    <li class="mb-2"><i class="bi bi-check-circle-fill text-accent me-2"></i>Роздягальня та душові</li>
                                    <li class="mb-2"><i class="bi bi-check-circle-fill text-accent me-2"></i>1 вступний інструктаж</li>
                                    <li class="mb-2 text-secondary"><i class="bi bi-x-circle me-2"></i>Групові заняття</li>
                                    <li class="mb-2 text-secondary"><i class="bi bi-x-circle me-2"></i>Сауна та SPA-зона</li>
                                </ul>
                                <a href="#trial" class="btn btn-outline-light w-100 rounded-pill fw-bold py-2">Обрати</a>
                            </div>
                        </div>
                    </div>
                    <!-- Тариф 2 (Популярний) -->
                    <div class="col-lg-4">
                        <div class="card bg-dark-card text-white border-2 border-accent p-4 rounded-4 h-100 pricing-card popular-card shadow-lg">
                            <div class="card-body text-center position-relative">
                                <span class="badge bg-accent text-dark position-absolute top-0 start-50 translate-middle px-3 py-2 rounded-pill fw-bold text-uppercase">Хіт продажів</span>
                                <h5 class="text-uppercase fw-bold text-accent mt-3 mb-3">Безліміт</h5>
                                <div class="display-4 fw-black mb-1">1 390 <span class="fs-5 fw-normal">грн/міс</span></div>
                                <p class="text-secondary small mb-4">Повний доступ 07:00 – 22:00</p>
                                <ul class="list-unstyled text-start mb-4">
                                    <li class="mb-2"><i class="bi bi-check-circle-fill text-accent me-2"></i>Тренажерний зал та кардіо</li>
                                    <li class="mb-2"><i class="bi bi-check-circle-fill text-accent me-2"></i>Всі групові тренування</li>
                                    <li class="mb-2"><i class="bi bi-check-circle-fill text-accent me-2"></i>Фінська сауна безлімітно</li>
                                    <li class="mb-2"><i class="bi bi-check-circle-fill text-accent me-2"></i>2 персональні тренування</li>
                                    <li class="mb-2"><i class="bi bi-check-circle-fill text-accent me-2"></i>Заморозка на 14 днів</li>
                                </ul>
                                <a href="#trial" class="btn btn-accent w-100 rounded-pill fw-bold py-3 text-uppercase">Обрати Безліміт</a>
                            </div>
                        </div>
                    </div>
                    <!-- Тариф 3 -->
                    <div class="col-lg-4">
                        <div class="card bg-dark-card text-white border border-secondary p-4 rounded-4 h-100 pricing-card">
                            <div class="card-body text-center">
                                <h5 class="text-uppercase fw-bold text-secondary mb-3">VIP Про</h5>
                                <div class="display-4 fw-black mb-1">2 490 <span class="fs-5 fw-normal">грн/міс</span></div>
                                <p class="text-secondary small mb-4">Максимум результату та комфорту</p>
                                <ul class="list-unstyled text-start mb-4">
                                    <li class="mb-2"><i class="bi bi-check-circle-fill text-accent me-2"></i>Все з тарифу «Безліміт»</li>
                                    <li class="mb-2"><i class="bi bi-check-circle-fill text-accent me-2"></i>8 персональних тренувань</li>
                                    <li class="mb-2"><i class="bi bi-check-circle-fill text-accent me-2"></i>План харчування від дієтолога</li>
                                    <li class="mb-2"><i class="bi bi-check-circle-fill text-accent me-2"></i>Власна шафка та рушники</li>
                                    <li class="mb-2"><i class="bi bi-check-circle-fill text-accent me-2"></i>Спортивні напої щоразу</li>
                                </ul>
                                <a href="#trial" class="btn btn-outline-light w-100 rounded-pill fw-bold py-2">Обрати</a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 5. Розклад занять (Таблиця Bootstrap) -->
        <section id="schedule" class="py-5 bg-dark text-white">
            <div class="container py-4">
                <div class="text-center mb-5">
                    <h6 class="text-accent text-uppercase fw-bold">Плануй тиждень</h6>
                    <h2 class="display-5 fw-black text-uppercase">Розклад занять</h2>
                    <div class="section-line mx-auto mt-3"></div>
                </div>
                <div class="table-responsive rounded-4 shadow">
                    <table class="table table-dark table-striped table-hover align-middle text-center mb-0 schedule-table">
                        <thead class="table-accent text-dark text-uppercase fw-bold">
                            <tr>
                                <th class="py-3">Час</th>
                                <th class="py-3">Понеділок</th>
                                <th class="py-3">Середа</th>
                                <th class="py-3">П'ятниця</th>
                                <th class="py-3">Субота</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td class="fw-bold text-accent">08:00</td>
                                <td><strong>Ранкова йога</strong><br><small class="text-secondary">Анна К.</small></td>
                                <td><strong>HIIT Cardio</strong><br><small class="text-secondary">Максим Д.</small></td>
                                <td><strong>Ранкова йога</strong><br><small class="text-secondary">Анна К.</small></td>
                                <td><strong>Стретчинг</strong><br><small class="text-secondary">Анна К.</small></td>
                            </tr>
                            <tr>
                                <td class="fw-bold text-accent">12:00</td>
                                <td><strong>Кросфіт Base</strong><br><small class="text-secondary">Олег В.</small></td>
                                <td><strong>Функціонал</strong><br><small class="text-secondary">Олег В.</small></td>
                                <td><strong>Кросфіт Pro</strong><br><small class="text-secondary">Максим Д.</small></td>
                                <td><strong>TRX Тренінг</strong><br><small class="text-secondary">Олег В.</small></td>
                            </tr>
                            <tr>
                                <td class="fw-bold text-accent">17:30</td>
                                <td><strong>Силовий Fullbody</strong><br><small class="text-secondary">Олег В.</small></td>
                                <td><strong>Бокс & Кардіо</strong><br><small class="text-secondary">Максим Д.</small></td>
                                <td><strong>Силовий Fullbody</strong><br><small class="text-secondary">Олег В.</small></td>
                                <td>—</td>
                            </tr>
                            <tr>
                                <td class="fw-bold text-accent">19:00</td>
                                <td><strong>Кросфіт Pro</strong><br><small class="text-secondary">Максим Д.</small></td>
                                <td><strong>Стретчинг</strong><br><small class="text-secondary">Анна К.</small></td>
                                <td><strong>HIIT Cardio</strong><br><small class="text-secondary">Максим Д.</small></td>
                                <td>—</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- 6. Секція "Тренери" -->
        <section id="trainers" class="py-5 bg-black text-white">
            <div class="container py-4">
                <div class="text-center mb-5">
                    <h6 class="text-accent text-uppercase fw-bold">Експерти</h6>
                    <h2 class="display-5 fw-black text-uppercase">Наші тренери</h2>
                    <div class="section-line mx-auto mt-3"></div>
                </div>
                <div class="row g-4">
                    <!-- Тренер 1 -->
                    <div class="col-md-4">
                        <div class="card bg-dark-card text-white border-0 rounded-4 overflow-hidden trainer-card h-100">
                            <img src="https://images.unsplash.com/photo-1567013127542-490d757e51fc?auto=format&fit=crop&w=600&q=80" class="card-img-top trainer-img" alt="Олег Войченко">
                            <div class="card-body text-center p-4">
                                <h4 class="fw-bold mb-1">Олег Войченко</h4>
                                <p class="text-accent fw-semibold mb-2">Старший тренер, Пауерліфтинг</p>
                                <p class="text-secondary small">Майстер спорту України. Досвід роботи 9 років. Спеціалізація: набір маси, реабілітація спини.</p>
                                <div class="d-flex justify-content-center gap-3 mt-3">
                                    <a href="#" class="text-light fs-5"><i class="bi bi-instagram"></i></a>
                                    <a href="#" class="text-light fs-5"><i class="bi bi-telegram"></i></a>
                                </div>
                            </div>
                        </div>
                    </div>
                    <!-- Тренер 2 -->
                    <div class="col-md-4">
                        <div class="card bg-dark-card text-white border-0 rounded-4 overflow-hidden trainer-card h-100">
                            <img src="https://images.unsplash.com/photo-1594381898411-846e7d193883?auto=format&fit=crop&w=600&q=80" class="card-img-top trainer-img" alt="Анна Коваленко">
                            <div class="card-body text-center p-4">
                                <h4 class="fw-bold mb-1">Анна Коваленко</h4>
                                <p class="text-accent fw-semibold mb-2">Фітнес, Йога & Стретчинг</p>
                                <p class="text-secondary small">Сертифікований нутриціолог. Допоможе схуднути без жорстких дієт та повернути легкість тілу.</p>
                                <div class="d-flex justify-content-center gap-3 mt-3">
                                    <a href="#" class="text-light fs-5"><i class="bi bi-instagram"></i></a>
                                    <a href="#" class="text-light fs-5"><i class="bi bi-telegram"></i></a>
                                </div>
                            </div>
                        </div>
                    </div>
                    <!-- Тренер 3 -->
                    <div class="col-md-4">
                        <div class="card bg-dark-card text-white border-0 rounded-4 overflow-hidden trainer-card h-100">
                            <img src="https://images.unsplash.com/photo-1583454110551-21f2fa2afe61?auto=format&fit=crop&w=600&q=80" class="card-img-top trainer-img" alt="Максим Демченко">
                            <div class="card-body text-center p-4">
                                <h4 class="fw-bold mb-1">Максим Демченко</h4>
                                <p class="text-accent fw-semibold mb-2">Кросфіт & Функціональний тренінг</p>
                                <p class="text-secondary small">Учасник національних змагань з кросфіту. Готує до марафонів та виводить витривалість на максимум.</p>
                                <div class="d-flex justify-content-center gap-3 mt-3">
                                    <a href="#" class="text-light fs-5"><i class="bi bi-instagram"></i></a>
                                    <a href="#" class="text-light fs-5"><i class="bi bi-telegram"></i></a>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 7. Віртуальний тур залом (Carousel з фото) -->
        <section id="tour" class="py-5 bg-dark text-white">
            <div class="container py-4">
                <div class="text-center mb-5">
                    <h6 class="text-accent text-uppercase fw-bold">Атмосфера</h6>
                    <h2 class="display-5 fw-black text-uppercase">Віртуальний тур залом</h2>
                    <div class="section-line mx-auto mt-3"></div>
                </div>
                <div id="gymTourCarousel" class="carousel slide rounded-4 overflow-hidden shadow-lg" data-bs-ride="carousel">
                    <div class="carousel-inner">
                        <div class="carousel-item active">
                            <img src="https://images.unsplash.com/photo-1540497077202-7c8a3999166f?auto=format&fit=crop&w=1400&q=80" class="d-block w-100 tour-img" alt="Зал силових тренажерів">
                            <div class="carousel-caption d-none d-md-block bg-dark bg-opacity-75 rounded-3 p-3">
                                <h5>Основний тренажерний зал</h5>
                                <p class="mb-0">Понад 50 сучасних тренажерів від світових брендів.</p>
                            </div>
                        </div>
                        <div class="carousel-item">
                            <img src="https://images.unsplash.com/photo-1571902943202-507ec2618e8f?auto=format&fit=crop&w=1400&q=80" class="d-block w-100 tour-img" alt="Кардіо-зона">
                            <div class="carousel-caption d-none d-md-block bg-dark bg-opacity-75 rounded-3 p-3">
                                <h5>Кардіо-зона</h5>
                                <p class="mb-0">Бігові доріжки, еліпси та гребні тренажери з панорамним видом.</p>
                            </div>
                        </div>
                        <div class="carousel-item">
                            <img src="https://images.unsplash.com/photo-1534258936925-c58bed479fcb?auto=format&fit=crop&w=1400&q=80" class="d-block w-100 tour-img" alt="Зона кросфіту">
                            <div class="carousel-caption d-none d-md-block bg-dark bg-opacity-75 rounded-3 p-3">
                                <h5>Функціональна зона</h5>
                                <p class="mb-0">Все необхідне для кросфіту, TRX та високоінтенсивних тренувань.</p>
                            </div>
                        </div>
                    </div>
                    <button class="carousel-control-prev" type="button" data-bs-target="#gymTourCarousel" data-bs-slide="prev">
                        <span class="carousel-control-prev-icon" aria-hidden="true"></span>
                        <span class="visually-hidden">Попереднє</span>
                    </button>
                    <button class="carousel-control-next" type="button" data-bs-target="#gymTourCarousel" data-bs-slide="next">
                        <span class="carousel-control-next-icon" aria-hidden="true"></span>
                        <span class="visually-hidden">Наступне</span>
                    </button>
                </div>
            </div>
        </section>

        <!-- 8. Форма для пробного заняття -->
        <section id="trial" class="py-5 bg-black text-white">
            <div class="container py-4">
                <div class="row justify-content-center">
                    <div class="col-lg-8">
                        <div class="card bg-dark-card border border-accent p-4 p-md-5 rounded-4 shadow-lg">
                            <div class="text-center mb-4">
                                <span class="badge bg-accent text-dark text-uppercase px-3 py-2 mb-2 fw-bold">Перший раз безкоштовно</span>
                                <h2 class="fw-black text-uppercase">Запишись на пробне заняття</h2>
                                <p class="text-secondary">Залиш заявку, і наш адміністратор зв'яжеться з тобою протягом 15 хвилин.</p>
                            </div>
                            <form id="trialForm">
                                <div class="row g-3">
                                    <div class="col-md-6">
                                        <label for="userName" class="form-label fw-semibold">Ваше ім'я</label>
                                        <input type="text" class="form-control form-control-lg bg-dark text-white border-secondary" id="userName" placeholder="Олександр" required>
                                    </div>
                                    <div class="col-md-6">
                                        <label for="userPhone" class="form-label fw-semibold">Номер телефону</label>
                                        <input type="tel" class="form-control form-control-lg bg-dark text-white border-secondary" id="userPhone" placeholder="+38 (0__) ___-__-__" required>
                                    </div>
                                    <div class="col-md-6">
                                        <label for="workoutType" class="form-label fw-semibold">Оберіть напрямок</label>
                                        <select class="form-select form-select-lg bg-dark text-white border-secondary" id="workoutType">
                                            <option value="gym">Тренажерний зал</option>
                                            <option value="crossfit">Кросфіт & HIIT</option>
                                            <option value="yoga">Йога & Стретчинг</option>
                                            <option value="personal">Персональне тренування</option>
                                        </select>
                                    </div>
                                    <div class="col-md-6">
                                        <label for="visitTime" class="form-label fw-semibold">Зручний час</label>
                                        <select class="form-select form-select-lg bg-dark text-white border-secondary" id="visitTime">
                                            <option value="morning">Ранок (07:00 – 12:00)</option>
                                            <option value="day">День (12:00 – 17:00)</option>
                                            <option value="evening">Вечір (17:00 – 22:00)</option>
                                        </select>
                                    </div>
                                    <div class="col-12 mt-4">
                                        <button type="submit" class="btn btn-accent btn-lg w-100 rounded-pill fw-bold text-uppercase py-3">
                                            Отримати безкоштовне тренування
                                        </button>
                                    </div>
                                </div>
                            </form>
                            <!-- Повідомлення про успішну відправку -->
                            <div id="formSuccess" class="alert alert-success mt-4 d-none text-center fw-bold" role="alert">
                                <i class="bi bi-check-circle-fill me-2"></i>Дякуємо! Вашу заявку прийнято. Ми зателефонуємо найближчим часом.
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Футер -->
    <footer class="bg-dark text-secondary py-4 border-top border-secondary">
        <div class="container">
            <div class="row align-items-center text-center text-md-start">
                <div class="col-md-4 mb-3 mb-md-0">
                    <span class="fw-black text-white fs-5"><i class="bi bi-lightning-charge-fill text-accent me-1"></i>IRON <span class="text-accent">PEAK</span></span>
                    <p class="small mb-0 mt-1">м. Кривий Ріг, пр. Поштовий, 42</p>
                </div>
                <div class="col-md-4 text-center mb-3 mb-md-0">
                    <p class="small mb-0">&copy; 2026 IRON PEAK Fitness Club. Всі права захищено.</p>
                </div>
                <div class="col-md-4 text-md-end">
                    <a href="#" class="text-secondary fs-5 me-3"><i class="bi bi-instagram"></i></a>
                    <a href="#" class="text-secondary fs-5 me-3"><i class="bi bi-facebook"></i></a>
                    <a href="#" class="text-secondary fs-5"><i class="bi bi-telegram"></i></a>
                </div>
            </div>
        </div>
    </footer>

    <!-- Bootstrap JS Bundle -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
    <!-- Простий скрипт для обробки форми -->
    <script>
        document.getElementById('trialForm').addEventListener('submit', function(e) {
            e.preventDefault();
            document.getElementById('formSuccess').classList.remove('d-none');
            this.reset();
        });
    </script>
</body>
</html>

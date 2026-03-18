<!DOCTYPE html>
<html lang="id" dir="ltr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jurumiyyah - Aplikasi Belajar Nahwu</title>
    <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Scheherazade+New:wght@400;700&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #1e3a5f;
            --primary-light: #2c5282;
            --secondary: #d4af37;
            --accent: #c9a227;
            --bg-light: #f8f9fa;
            --bg-cream: #fefcf3;
            --text-dark: #1a202c;
            --text-muted: #4a5568;
            --border: #e2e8f0;
            --success: #38a169;
            --danger: #e53e3e;
            --warning: #d69e2e;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--bg-cream);
            color: var(--text-dark);
            line-height: 1.6;
        }

        .arabic {
            font-family: 'Amiri', 'Scheherazade New', serif;
            direction: rtl;
            line-height: 2;
        }

        /* Navigation */
        .navbar {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            color: white;
            padding: 1rem 2rem;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1);
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: opacity 0.3s;
            cursor: pointer;
        }

        .nav-links a:hover, .nav-links a.active {
            opacity: 0.8;
            border-bottom: 2px solid var(--secondary);
        }

        /* Mobile Menu */
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: white;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Main Content */
        .main-content {
            margin-top: 80px;
            min-height: calc(100vh - 80px);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem;
        }

        /* Hero Section */
        .hero {
            text-align: center;
            padding: 3rem 1rem;
            background: linear-gradient(135deg, var(--bg-light) 0%, var(--bg-cream) 100%);
            border-radius: 20px;
            margin-bottom: 2rem;
            border: 2px solid var(--secondary);
        }

        .hero h1 {
            font-size: 2.5rem;
            color: var(--primary);
            margin-bottom: 1rem;
        }

        .hero .subtitle {
            color: var(--text-muted);
            font-size: 1.1rem;
            max-width: 600px;
            margin: 0 auto;
        }

        .bismillah {
            font-size: 2rem;
            color: var(--primary);
            margin-bottom: 1rem;
            font-family: 'Amiri', serif;
        }

        /* Dashboard Grid */
        .dashboard-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-bottom: 2rem;
        }

        .stat-card {
            background: white;
            padding: 1.5rem;
            border-radius: 12px;
            box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1);
            border-right: 4px solid var(--secondary);
            transition: transform 0.3s;
        }

        .stat-card:hover {
            transform: translateY(-5px);
        }

        .stat-card h3 {
            color: var(--text-muted);
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            margin-bottom: 0.5rem;
        }

        .stat-card .value {
            font-size: 2rem;
            font-weight: 700;
            color: var(--primary);
        }

        /* Bab Section */
        .bab-section {
            background: white;
            border-radius: 16px;
            padding: 2rem;
            margin-bottom: 2rem;
            box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1);
        }

        .bab-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
            padding-bottom: 1rem;
            border-bottom: 2px solid var(--border);
        }

        .bab-title {
            font-size: 1.5rem;
            color: var(--primary);
            display: flex;
            align-items: center;
            gap: 0.75rem;
        }

        .bab-number {
            background: var(--secondary);
            color: var(--primary);
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
        }

        /* Materi List */
        .materi-list {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .materi-item {
            background: var(--bg-light);
            padding: 1.25rem;
            border-radius: 12px;
            border-right: 4px solid var(--primary);
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .materi-item:hover {
            background: var(--bg-cream);
            border-right-color: var(--secondary);
            transform: translateX(-5px);
        }

        .materi-item.completed {
            border-right-color: var(--success);
            background: #f0fff4;
        }

        .materi-name {
            font-weight: 600;
            color: var(--text-dark);
        }

        .materi-name .arabic {
            color: var(--primary);
            font-size: 1.1rem;
            margin-right: 0.5rem;
        }

        .materi-status {
            font-size: 0.875rem;
            color: var(--text-muted);
        }

        /* Content Page */
        .content-page {
            display: none;
            background: white;
            border-radius: 16px;
            padding: 2.5rem;
            box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1);
        }

        .content-page.active {
            display: block;
        }

        .breadcrumb {
            margin-bottom: 2rem;
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        .breadcrumb span {
            cursor: pointer;
            color: var(--primary);
        }

        .breadcrumb span:hover {
            text-decoration: underline;
        }

        /* Kitab Content Styling */
        .kitab-content {
            line-height: 2;
        }

        .kitab-header {
            text-align: center;
            margin-bottom: 3rem;
            padding-bottom: 2rem;
            border-bottom: 3px double var(--secondary);
        }

        .kitab-title {
            font-size: 2rem;
            color: var(--primary);
            margin-bottom: 0.5rem;
        }

        .kitab-subtitle {
            color: var(--text-muted);
            font-size: 1.1rem;
        }

        .matn-section {
            margin-bottom: 3rem;
            padding: 2rem;
            background: var(--bg-cream);
            border-radius: 12px;
            border: 1px solid var(--border);
        }

        .matn-title {
            font-size: 1.25rem;
            color: var(--primary);
            margin-bottom: 1.5rem;
            padding-bottom: 0.75rem;
            border-bottom: 2px solid var(--secondary);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .matn-title .arabic {
            font-size: 1.5rem;
            font-weight: 700;
        }

        .matn-text {
            font-size: 1.25rem;
            line-height: 2.5;
            margin-bottom: 1.5rem;
            text-align: justify;
            text-align-last: right;
        }

        .matn-translation {
            background: white;
            padding: 1.5rem;
            border-radius: 8px;
            border-right: 4px solid var(--primary);
            margin-bottom: 1.5rem;
            font-size: 1rem;
            line-height: 1.8;
        }

        .matn-explanation {
            background: #ebf8ff;
            padding: 1.5rem;
            border-radius: 8px;
            border-right: 4px solid var(--primary-light);
        }

        .matn-explanation h4 {
            color: var(--primary);
            margin-bottom: 1rem;
            font-size: 1.1rem;
        }

        .example-box {
            background: white;
            padding: 1.25rem;
            border-radius: 8px;
            margin: 1rem 0;
            border: 1px solid var(--border);
        }

        .example-arabic {
            font-size: 1.3rem;
            color: var(--primary);
            margin-bottom: 0.5rem;
        }

        .example-meaning {
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        /* Quiz Section */
        .quiz-container {
            background: white;
            border-radius: 16px;
            padding: 2rem;
            box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1);
        }

        .quiz-header {
            text-align: center;
            margin-bottom: 2rem;
        }

        .quiz-progress {
            width: 100%;
            height: 8px;
            background: var(--border);
            border-radius: 4px;
            margin-bottom: 2rem;
            overflow: hidden;
        }

        .quiz-progress-bar {
            height: 100%;
            background: linear-gradient(90deg, var(--primary) 0%, var(--secondary) 100%);
            transition: width 0.3s;
        }

        .question-card {
            background: var(--bg-light);
            padding: 2rem;
            border-radius: 12px;
            margin-bottom: 1.5rem;
        }

        .question-number {
            color: var(--secondary);
            font-weight: 700;
            margin-bottom: 1rem;
        }

        .question-text {
            font-size: 1.1rem;
            margin-bottom: 1.5rem;
            line-height: 1.8;
        }

        .question-text .arabic {
            font-size: 1.4rem;
            color: var(--primary);
            display: block;
            margin: 1rem 0;
        }

        .options {
            display: flex;
            flex-direction: column;
            gap: 0.75rem;
        }

        .option {
            background: white;
            padding: 1rem 1.25rem;
            border-radius: 8px;
            border: 2px solid var(--border);
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .option:hover {
            border-color: var(--primary);
            background: var(--bg-cream);
        }

        .option.selected {
            border-color: var(--primary);
            background: #ebf8ff;
        }

        .option.correct {
            border-color: var(--success);
            background: #f0fff4;
        }

        .option.wrong {
            border-color: var(--danger);
            background: #fff5f5;
        }

        .option-letter {
            width: 32px;
            height: 32px;
            border-radius: 50%;
            background: var(--border);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            color: var(--text-muted);
        }

        .option.selected .option-letter {
            background: var(--primary);
            color: white;
        }

        .quiz-actions {
            display: flex;
            gap: 1rem;
            justify-content: center;
            margin-top: 2rem;
        }

        .btn {
            padding: 0.875rem 2rem;
            border-radius: 8px;
            border: none;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 1rem;
        }

        .btn-primary {
            background: var(--primary);
            color: white;
        }

        .btn-primary:hover {
            background: var(--primary-light);
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(30, 58, 95, 0.3);
        }

        .btn-secondary {
            background: var(--secondary);
            color: var(--primary);
        }

        .btn-outline {
            background: transparent;
            border: 2px solid var(--primary);
            color: var(--primary);
        }

        /* PDF Viewer Placeholder */
        .pdf-viewer {
            background: white;
            border-radius: 16px;
            padding: 3rem;
            text-align: center;
            box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1);
        }

        .pdf-icon {
            font-size: 4rem;
            color: var(--danger);
            margin-bottom: 1rem;
        }

        /* Shorof Tables */
        .shorof-section {
            background: white;
            border-radius: 16px;
            padding: 2rem;
            margin-bottom: 2rem;
            box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1);
        }

        .tasrif-table {
            width: 100%;
            border-collapse: collapse;
            margin: 1.5rem 0;
            font-size: 1.1rem;
        }

        .tasrif-table th {
            background: var(--primary);
            color: white;
            padding: 1rem;
            text-align: center;
            font-weight: 600;
        }

        .tasrif-table td {
            padding: 1rem;
            text-align: center;
            border: 1px solid var(--border);
            font-family: 'Amiri', serif;
            font-size: 1.2rem;
        }

        .tasrif-table tr:nth-child(even) {
            background: var(--bg-light);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background: var(--primary);
                flex-direction: column;
                padding: 1rem;
            }

            .nav-links.active {
                display: flex;
            }

            .mobile-menu-btn {
                display: block;
            }

            .hero h1 {
                font-size: 1.75rem;
            }

            .dashboard-grid {
                grid-template-columns: 1fr;
            }

            .container {
                padding: 1rem;
            }

            .matn-text {
                font-size: 1.1rem;
            }
        }

        /* Utility Classes */
        .text-center { text-align: center; }
        .mt-2 { margin-top: 2rem; }
        .mb-2 { margin-bottom: 2rem; }
        .hidden { display: none; }

        /* Animation */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .fade-in {
            animation: fadeIn 0.5s ease-out;
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav class="navbar">
        <div class="nav-container">
            <div class="logo">
                📖 Jurumiyyah
            </div>
            <button class="mobile-menu-btn" onclick="toggleMenu()">☰</button>
            <ul class="nav-links" id="navLinks">
                <li><a href="#" onclick="showPage('home')" class="active">Beranda</a></li>
                <li><a href="#" onclick="showPage('materi')">Materi</a></li>
                <li><a href="#" onclick="showPage('quiz')">Kuis</a></li>
                <li><a href="#" onclick="showPage('kitab')">Kitab PDF</a></li>
                <li><a href="#" onclick="showPage('shorof')">Shorof</a></li>
            </ul>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="main-content">
        <!-- HOME PAGE -->
        <div id="home" class="page active">
            <div class="container">
                <div class="hero fade-in">
                    <div class="bismillah">بِسْمِ اللهِ الرَّحْمَنِ الرَّحِيمِ</div>
                    <h1>Kitab Jurumiyyah</h1>
                    <p class="subtitle">Pelajari ilmu nahwu secara sistematis dari kitab Matn al-Ajurrumiyyah dengan penjelasan lengkap dan kuis interaktif</p>
                </div>

                <div class="dashboard-grid">
                    <div class="stat-card">
                        <h3>Progress Belajar</h3>
                        <div class="value" id="progressValue">0%</div>
                    </div>
                    <div class="stat-card">
                        <h3>Bab Selesai</h3>
                        <div class="value" id="completedBabs">0/5</div>
                    </div>
                    <div class="stat-card">
                        <h3>Total Kuis</h3>
                        <div class="value" id="totalQuiz">0</div>
                    </div>
                    <div class="stat-card">
                        <h3>Rata-rata Nilai</h3>
                        <div class="value" id="avgScore">0</div>
                    </div>
                </div>

                <div class="bab-section">
                    <div class="bab-header">
                        <h2 class="bab-title">
                            <span class="bab-number">1</span>
                            Pendahuluan & Dasar Kalam
                        </h2>
                    </div>
                    <div class="materi-list">
                        <div class="materi-item" onclick="showMateri('kalam')">
                            <div class="materi-name">
                                <span class="arabic">باب الكلام</span> - Bab Kalam
                            </div>
                            <span class="materi-status">Pelajari definisi kalam menurut ahli nahwu</span>
                        </div>
                        <div class="materi-item" onclick="showMateri('pembagian-kata')">
                            <div class="materi-name">
                                <span class="arabic">أقسام الكلام</span> - Pembagian Kata
                            </div>
                            <span class="materi-status">Isim, Fi'il, dan Huruf</span>
                        </div>
                        <div class="materi-item" onclick="showMateri('irab')">
                            <div class="materi-name">
                                <span class="arabic">باب الإعراب</span> - Bab I'rab
                            </div>
                            <span class="materi-status">Perubahan akhir kata</span>
                        </div>
                        <div class="materi-item" onclick="showMateri('tanda-irab')">
                            <div class="materi-name">
                                <span class="arabic">باب معرفة علامات الإعراب</span> - Tanda-tanda I'rab
                            </div>
                            <span class="materi-status">Rafa', Nashab, Khafadh, Jazm</span>
                        </div>
       <!-- LANJUTAN SETELAH BAB I'RAB -->

        <!-- Bab Tanda-tanda I'rab -->
        <div id="tanda-irab" class="content-page">
            <div class="container">
                <div class="breadcrumb">
                    <span onclick="showPage('home')">Beranda</span> / <span onclick="showPage('materi')">Materi</span> / Tanda-tanda I'rab
                </div>
                
                <div class="kitab-content">
                    <div class="kitab-header">
                        <h1 class="kitab-title arabic">باب معرفة علامات الإعراب</h1>
                        <p class="kitab-subtitle">Bab tentang Tanda-tanda I'rab</p>
                    </div>

                    <div class="matn-section">
                        <h3 class="matn-title">
                            <span class="arabic">لِلرَّفْعِ أَرْبَعُ عَلَامَاتٍ</span> - Tanda Rafa' (4)
                        </h3>
                        
                        <div class="matn-text arabic">
                            لِلرَّفْعِ أَرْبَعُ عَلَامَاتٍ: الْأُولَى: الضَّمَّةُ، وَالثَّانِيَةُ: الْوَاوُ، وَالثَّالِثَةُ: الْأَلِفُ، وَالرَّابِعَةُ: النُّونُ.
                        </div>

                        <div class="matn-explanation">
                            <h4>1. الضَّمَّةُ (Dhammah) - Tanda Rafa' Utama</h4>
                            <p>Dhammah digunakan untuk rafa' dalam 4 tempat:</p>
                            
                            <div class="example-box">
                                <p><strong>أ) الاسم المفرد</strong> (Isim Tunggal)</p>
                                <p class="example-arabic">جَاءَ زَيْدٌ</p>
                                <p class="example-meaning">"Telah datang Zaid" → زَيْدٌ marfu' dengan dhammah</p>
                            </div>

                            <div class="example-box">
                                <p><strong>ب) جمع التكسير</strong> (Jamak Tasrih)</p>
                                <p class="example-arabic">جَاءَ الرِّجَالُ</p>
                                <p class="example-meaning">"Telah datang para laki-laki" → الرِّجَالُ marfu' dengan dhammah</p>
                            </div>

                            <div class="example-box">
                                <p><strong>ج) جمع المؤنث السالم</strong> (Jamak Muannats Salim)</p>
                                <p class="example-arabic">جَاءَتِ الطَّالِبَاتُ</p>
                                <p class="example-meaning">"Telah datang para pelajar perempuan" → الطَّالِبَاتُ marfu' dengan dhammah</p>
                            </div>

                            <div class="example-box">
                                <p><strong>د) الفعل المضارع الذي لم يتصل بآخره شيء</strong> (Fi'il Mudhari' yang tidak ada yang menempel di akhirnya)</p>
                                <p class="example-arabic">يَذْهَبُ زَيْدٌ</p>
                                <p class="example-meaning">"Zaid pergi" → يَذْهَبُ marfu' dengan dhammah</p>
                            </div>
                        </div>

                        <div class="matn-explanation" style="margin-top: 2rem;">
                            <h4>2. الْوَاوُ (Wawu) - Tanda Rafa'</h4>
                            <p>Wawu digunakan untuk rafa' dalam 2 tempat:</p>
                            
                            <div class="example-box">
                                <p><strong>أ) جمع المذكر السالم</strong> (Jamak Mudzakar Salim)</p>
                                <p class="example-arabic">جَاءَ الْمُعَلِّمُونَ</p>
                                <p class="example-meaning">"Telah datang para guru laki-laki" → الْمُعَلِّمُونَ marfu' dengan wawu</p>
                            </div>

                            <div class="example-box">
                                <p><strong>ب) الأسماء الخمسة المضافة</strong> (Asma'ul Khamsah yang dimudhaf)</p>
                                <p class="example-arabic">جَاءَ أَبُوكَ</p>
                                <p class="example-meaning">"Telah datang ayahmu" → أَبُوكَ marfu' dengan wawu</p>
                                <p style="margin-top: 0.5rem; font-size: 0.9rem; color: var(--text-muted);">Asma'ul Khamsah: أَبُوكَ، أَخُوكَ، حَمُوكَ، فُوكَ، ذُو مَالٍ</p>
                            </div>
                        </div>

                        <div class="matn-explanation" style="margin-top: 2rem;">
                            <h4>3. الْأَلِفُ (Alif) - Tanda Rafa'</h4>
                            <p>Alif digunakan untuk rafa' dalam 1 tempat:</p>
                            
                            <div class="example-box">
                                <p><strong>تثنية الأسماء</strong> (Tasniyah Isim)</p>
                                <p class="example-arabic">جَاءَ الرَّجُلَانِ</p>
                                <p class="example-meaning">"Telah datang dua laki-laki" → الرَّجُلَانِ marfu' dengan alif</p>
                            </div>
                        </div>

                        <div class="matn-explanation" style="margin-top: 2rem;">
                            <h4>4. النُّونُ (Nun) - Tanda Rafa'</h4>
                            <p>Nun digunakan untuk rafa' dalam 1 tempat:</p>
                            
                            <div class="example-box">
                                <p><strong>الأفعال الخمسة</strong> (Al-Af'alul Khamsah - Fi'il Mudhari' yang disambung dengan domir)</p>
                                <p class="example-arabic">يَذْهَبَانِ (dua laki-laki)</p>
                                <p class="example-meaning">"Keduanya pergi" → يَذْهَبَانِ marfu' dengan nun (alif+nis)</p>
                                
                                <p class="example-arabic" style="margin-top: 1rem;">يَذْهَبُونَ (mereka laki-laki)</p>
                                <p class="example-meaning">"Mereka pergi" → يَذْهَبُونَ marfu' dengan nun (wawu+nis)</p>
                                
                                <p class="example-arabic" style="margin-top: 1rem;">تَذْهَبِينَ (kamu perempuan)</p>
                                <p class="example-meaning">"Kamu pergi" → تَذْهَبِينَ marfu' dengan nun (ya'+nis)</p>
                            </div>
                        </div>
                    </div>

                    <div class="matn-section">
                        <h3 class="matn-title">
                            <span class="arabic">لِلنَّصْبِ خَمْسُ عَلَامَاتٍ</span> - Tanda Nashab (5)
                        </h3>
                        
                        <div class="matn-text arabic">
                            لِلنَّصْبِ خَمْسُ عَلَامَاتٍ: الْأُولَى: الْفَتْحَةُ، وَالثَّانِيَةُ: الْأَلِفُ، وَالثَّالِثَةُ: الْكَسْرَةُ، وَالرَّابِعَةُ: الْيَاءُ، وَالْخَامِسَةُ: حَذْفُ النُّونِ.
                        </div>

                        <div class="matn-explanation">
                            <h4>1. الْفَتْحَةُ (Fathah) - Tanda Nashab Utama</h4>
                            <p>Fathah digunakan untuk nashab dalam 3 tempat:</p>
                            
                            <div class="example-box">
                                <p><strong>أ) الاسم المفرد</strong></p>
                                <p class="example-arabic">رَأَيْتُ زَيْدًا</p>
                                <p class="example-meaning">"Aku melihat Zaid" → زَيْدًا manshub dengan fathah</p>
                            </div>

                            <div class="example-box">
                                <p><strong>ب) جمع التكسير</strong></p>
                                <p class="example-arabic">رَأَيْتُ الرِّجَالَ</p>
                                <p class="example-meaning">"Aku melihat para laki-laki" → الرِّجَالَ manshub dengan fathah</p>
                            </div>

                            <div class="example-box">
                                <p><strong>ج) الفعل المضارع إذا دخل عليه ناصب ولم يتصل بآخره شيء</strong></p>
                                <p class="example-arabic">لَنْ يَذْهَبَ زَيْدٌ</p>
                                <p class="example-meaning">"Zaid tidak akan pergi" → يَذْهَبَ manshub dengan fathah karena lan</p>
                            </div>
                        </div>

                        <div class="matn-explanation" style="margin-top: 2rem;">
                            <h4>2. الْأَلِفُ (Alif) - Tanda Nashab</h4>
                            <p>Alif digunakan untuk nashab dalam 1 tempat:</p>
                            
                            <div class="example-box">
                                <p><strong>الأسماء الخمسة المضافة</strong></p>
                                <p class="example-arabic">رَأَيْتُ أَبَاكَ</p>
                                <p class="example-meaning">"Aku melihat ayahmu" → أَبَاكَ manshub dengan alif</p>
                            </div>
                        </div>

                        <div class="matn-explanation" style="margin-top: 2rem;">
                            <h4>3. الْكَسْرَةُ (Kasrah) - Tanda Nashab Khusus</h4>
                            <p>Kasrah digunakan untuk nashab dalam 1 tempat:</p>
                            
                            <div class="example-box">
                                <p><strong>جمع المؤنث السالم</strong></p>
                                <p class="example-arabic">رَأَيْتُ الطَّالِبَاتِ</p>
                                <p class="example-meaning">"Aku melihat para pelajar perempuan" → الطَّالِبَاتِ manshub dengan kasrah</p>
                            </div>
                        </div>

                        <div class="matn-explanation" style="margin-top: 2rem;">
                            <h4>4. الْيَاءُ (Ya') - Tanda Nashab</h4>
                            <p>Ya' digunakan untuk nashab dalam 2 tempat:</p>
                            
                            <div class="example-box">
                                <p><strong>أ) التثنية</strong></p>
                                <p class="example-arabic">رَأَيْتُ الرَّجُلَيْنِ</p>
                                <p class="example-meaning">"Aku melihat dua laki-laki" → الرَّجُلَيْنِ manshub dengan ya'</p>
                            </div>

                            <div class="example-box">
                                <p><strong>ب) جمع المذكر السالم</strong></p>
                                <p class="example-arabic">رَأَيْتُ الْمُعَلِّمِينَ</p>
                                <p class="example-meaning">"Aku melihat para guru laki-laki" → الْمُعَلِّمِينَ manshub dengan ya'</p>
                            </div>
                        </div>

                        <div class="matn-explanation" style="margin-top: 2rem;">
                            <h4>5. حَذْفُ النُّونِ (Hapus Nun) - Tanda Nashab</h4>
                            <p>Hapus nun digunakan untuk nashab dalam 1 tempat:</p>
                            
                            <div class="example-box">
                                <p><strong>الأفعال الخمسة</strong></p>
                                <p class="example-arabic">لَنْ يَذْهَبَا (dua laki-laki)</p>
                                <p class="example-meaning">"Keduanya tidak akan pergi" → يَذْهَبَا mansub dengan hapus nun (asalnya يَذْهَبَانِ)</p>
                                
                                <p class="example-arabic" style="margin-top: 1rem;">لَنْ يَذْهَبُوا (mereka laki-laki)</p>
                                <p class="example-meaning">"Mereka tidak akan pergi" → يَذْهَبُوا mansub dengan hapus nun (asalnya يَذْهَبُونَ)</p>
                            </div>
                        </div>
                    </div>

                    <div class="matn-section">
                        <h3 class="matn-title">
                            <span class="arabic">لِلْخَفْضِ ثَلَاثُ عَلَامَاتٍ</span> - Tanda Khafdh (3)
                        </h3>
                        
                        <div class="matn-text arabic">
                            لِلْخَفْضِ ثَلَاثُ عَلَامَاتٍ: الْأُولَى: الْكَسْرَةُ، وَالثَّانِيَةُ: الْيَاءُ، وَالثَّالِثَةُ: الْفَتْحَةُ.
                        </div>

                        <div class="matn-explanation">
                            <h4>1. الْكَسْرَةُ (Kasrah) - Tanda Khafdh Utama</h4>
                            <p>Kasrah digunakan untuk khafdh dalam 3 tempat:</p>
                            
                            <div class="example-box">
                                <p><strong>أ) الاسم المفرد المنصرف</strong></p>
                                <p class="example-arabic">مَرَرْتُ بِزَيْدٍ</p>
                                <p class="example-meaning">"Aku lewat di Zaid" → زَيْدٍ makhfudh dengan kasrah karena bi</p>
                            </div>

                            <div class="example-box">
                                <p><strong>ب) جمع التكسير المنصرف</strong></p>
                                <p class="example-arabic">مَرَرْتُ بِالرِّجَالِ</p>
                                <p class="example-meaning">"Aku lewat di para laki-laki" → الرِّجَالِ makhfudh dengan kasrah</p>
                            </div>

                            <div class="example-box">
                                <p><strong>ج) جمع المؤنث السالم</strong></p>
                                <p class="example-arabic">مَرَرْتُ بِالطَّالِبَاتِ</p>
                                <p class="example-meaning">"Aku lewat di para pelajar perempuan" → الطَّالِبَاتِ makhfudh dengan kasrah</p>
                            </div>
                        </div>

                        <div class="matn-explanation" style="margin-top: 2rem;">
                            <h4>2. الْيَاءُ (Ya') - Tanda Khafdh</h4>
                            <p>Ya' digunakan untuk khafdh dalam 3 tempat:</p>
                            
                            <div class="example-box">
                                <p><strong>أ) الأسماء الخمسة المضافة</strong></p>
                                <p class="example-arabic">مَرَرْتُ بِأَبِيكَ</p>
                                <p class="example-meaning">"Aku lewat di ayahmu" → أَبِيكَ makhfudh dengan ya'</p>
                            </div>

                            <div class="example-box">
                                <p><strong>ب) التثنية</strong></p>
                                <p class="example-arabic">مَرَرْتُ بِالرَّجُلَيْنِ</p>
                                <p class="example-meaning">"Aku lewat di dua laki-laki" → الرَّجُلَيْنِ makhfudh dengan ya'</p>
                            </div>

                            <div class="example-box">
                                <p><strong>ج) جمع المذكر السالم</strong></p>
                                <p class="example-arabic">مَرَرْتُ بِالْمُعَلِّمِينَ</p>
                                <p class="example-meaning">"Aku lewat di para guru laki-laki" → الْمُعَلِّمِينَ makhfudh dengan ya'</p>
                            </div>
                        </div>

                        <div class="matn-explanation" style="margin-top: 2rem;">
                            <h4>3. الْفَتْحَةُ (Fathah) - Tanda Khafdh Khusus</h4>
                            <p>Fathah digunakan untuk khafdh dalam 1 tempat:</p>
                            
                            <div class="example-box">
                                <p><strong>الاسم الذي لا ينصرف</strong> (Isim yang tidak bisa ditanwin)</p>
                                <p class="example-arabic">مَرَرْتُ بِعُمَرَ</p>
                                <p class="example-meaning">"Aku lewat di Umar" → عُمَرَ makhfudh dengan fathah (bisa ditanwin)</p>
                                
                                <p style="margin-top: 1rem; font-size: 0.9rem; color: var(--text-muted);">
                                    Isim yang tidak bisa ditanwin antara lain: nama asing lebih dari 3 huruf, nama perempuan, nama berpola fu'ala seperti عُمَرَ, nama berpola fi'il seperti أَحْمَدَ, dll.
                                </p>
                            </div>
                        </div>
                    </div>

                    <div class="matn-section">
                        <h3 class="matn-title">
                            <span class="arabic">لِلْجَزْمِ عَلَامَتَانِ</span> - Tanda Jazm (2)
                        </h3>
                        
                        <div class="matn-text arabic">
                            لِلْجَزْمِ عَلَامَتَانِ: الْأُولَى: السُّكُونُ، وَالثَّانِيَةُ: الْحَذْفُ.
                        </div>

                        <div class="matn-explanation">
                            <h4>1. السُّكُونُ (Sukun) - Tanda Jazm Utama</h4>
                            <p>Sukun digunakan untuk jazm dalam 1 tempat:</p>
                            
                            <div class="example-box">
                                <p><strong>الفعل المضارع الصحيح الآخر</strong> (Fi'il Mudhari' yang akhirnya huruf shahih/bukan 'illat)</p>
                                <p class="example-arabic">لَمْ يَذْهَبْ زَيْدٌ</p>
                                <p class="example-meaning">"Zaid tidak pergi" → يَذْهَبْ majzum dengan sukun karena lam</p>
                            </div>
                        </div>

                        <div class="matn-explanation" style="margin-top: 2rem;">
                            <h4>2. الْحَذْفُ (Hapus/Hadzf) - Tanda Jazm</h4>
                            <p>Hapus digunakan untuk jazm dalam 2 tempat:</p>
                            
                            <div class="example-box">
                                <p><strong>أ) الفعل المضارع المعتل الآخر</strong> (Fi'il Mudhari' yang akhirnya huruf 'illat: alif, wawu, ya')</p>
                                <p class="example-arabic">لَمْ يَدْعُ (asalnya يَدْعُو)</p>
                                <p class="example-meaning">"Dia tidak memanggil" → يَدْعُ majzum dengan hapus wawu</p>
                                
                                <p class="example-arabic" style="margin-top: 1rem;">لَمْ يَخْشَ (asalnya يَخْشَى)</p>
                                <p class="example-meaning">"Dia tidak takut" → يَخْشَ majzum dengan hapus ya'</p>
                            </div>

                            <div class="example-box">
                                <p><strong>ب) الأفعال الخمسة</strong></p>
                                <p class="example-arabic">لَمْ يَذْهَبَا (asalnya يَذْهَبَانِ)</p>
                                <p class="example-meaning">"Keduanya tidak pergi" → يَذْهَبَا majzum dengan hapus nun</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Bab Fashl Mu'rabat -->
        <div id="fashl-murabat" class="content-page">
            <div class="container">
                <div class="breadcrumb">
                    <span onclick="showPage('home')">Beranda</span> / <span onclick="showPage('materi')">Materi</span> / Fashl Mu'rabat
                </div>
                
                <div class="kitab-content">
                    <div class="kitab-header">
                        <h1 class="kitab-title arabic">فصل المعربات</h1>
                        <p class="kitab-subtitle">Ringkasan Kata-kata yang Di-i'rab</p>
                    </div>

                    <div class="matn-section">
                        <h3 class="matn-title">
                            <span class="arabic">المعربات قسمان</span> - Dua Kategori Mu'rabat
                        </h3>
                        
                        <div class="matn-text arabic">
                            الْمُعْرَبَاتُ قِسْمَانِ: الْأَوَّلُ: قِسْمٌ يُعْرَبُ بِالْحَرَكَاتِ، وَالثَّانِي: قِسْمٌ يُعْرَبُ بِالْحُرُوفِ.
                        </div>

                        <div class="matn-explanation">
                            <h4>1. Yang Di-i'rab dengan Harakat (الحركات)</h4>
                            <

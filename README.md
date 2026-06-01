<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>شرکت تولید و تجارت قدیر - تولیدکننده رنگ‌های صنعتی</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Tahoma', 'Arial', sans-serif;
            line-height: 1.8;
            color: #333;
            background-color: 
;
        }

        /* Header & Navigation */
        header {
            background: linear-gradient(135deg, 
 0%, 
 100%);
            color: white;
            padding: 1rem 0;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        nav {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2rem;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            color: white;
            text-decoration: none;
            transition: color 0.3s;
            font-weight: 500;
        }

        nav a:hover {
            color: 
;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, 
 0%, 
 100%);
            color: white;
            text-align: center;
            padding: 6rem 2rem;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
        }

        .btn {
            display: inline-block;
            padding: 1rem 2rem;
            background-color: 
;
            color: #333;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            margin: 0.5rem;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }

        /* Container */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 4rem 2rem;
        }

        /* Section Styles */
        section {
            background: white;
            margin-bottom: 2rem;
            padding: 3rem;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        h2 {
            color: 
;
            font-size: 2.5rem;
            margin-bottom: 2rem;
            text-align: center;
            position: relative;
            padding-bottom: 1rem;
        }

        h2::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 3px;
            background: 
;
        }

        h3 {
            color: 
;
            font-size: 1.8rem;
            margin: 2rem 0 1rem;
        }

        /* Features Grid */
        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .feature-box {
            background: 
;
            padding: 2rem;
            border-radius: 10px;
            text-align: center;
            transition: transform 0.3s;
            border: 2px solid 
;
        }

        .feature-box:hover {
            transform: translateY(-5px);
            border-color: 
;
        }

        .feature-box h4 {
            color: 
;
            margin-bottom: 1rem;
            font-size: 1.3rem;
        }

        /* Products Grid */
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .product-card {
            background: linear-gradient(135deg, 
 0%, 
 100%);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }

        .product-card:hover {
            transform: scale(1.05);
        }

        .product-card h3 {
            color: 
;
            margin-top: 0;
        }

        .product-card ul {
            list-style: none;
            padding-right: 0;
        }

        .product-card li {
            padding: 0.5rem 0;
            border-bottom: 1px solid rgba(0,0,0,0.1);
        }

        .product-card li:before {
            content: "✓ ";
            color: 
;
            font-weight: bold;
            margin-left: 0.5rem;
        }

        /* Contact Form */
        .contact-form {
            max-width: 600px;
            margin: 2rem auto;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: bold;
            color: 
;
        }

        input, textarea, select {
            width: 100%;
            padding: 0.8rem;
            border: 2px solid 
;
            border-radius: 5px;
            font-family: 'Tahoma', 'Arial', sans-serif;
            transition: border-color 0.3s;
        }

        input:focus, textarea:focus, select:focus {
            outline: none;
            border-color: 
;
        }

        textarea {
            min-height: 150px;
            resize: vertical;
        }

        button[type="submit"] {
            width: 100%;
            padding: 1rem;
            background: linear-gradient(135deg, 
 0%, 
 100%);
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.3s;
        }

        button[type="submit"]:hover {
            transform: translateY(-2px);
        }

        /* Contact Info */
        .contact-info {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin: 2rem 0;
        }

        .contact-box {
            background: 
;
            padding: 1.5rem;
            border-radius: 10px;
            text-align: center;
        }

        .contact-box h4 {
            color: 
;
            margin-bottom: 1rem;
        }

        /* FAQ */
        .faq-item {
            background: 
;
            padding: 1.5rem;
            margin-bottom: 1rem;
            border-radius: 10px;
            border-right: 4px solid 
;
        }

        .faq-item h4 {
            color: 
;
            margin-bottom: 0.5rem;
        }

        /* Footer */
        footer {
            background: 
;
            color: white;
            padding: 3rem 2rem 1rem;
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .footer-section h4 {
            color: 
;
            margin-bottom: 1rem;
        }

        .footer-section ul {
            list-style: none;
        }

        .footer-section a {
            color: white;
            text-decoration: none;
            display: block;
            padding: 0.3rem 0;
            transition: color 0.3s;
        }

        .footer-section a:hover {
            color: 
;
        }

        .copyright {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.1);
        }

        /* Responsive */
        @media (max-width: 768px) {
            nav ul {
                flex-direction: column;
                gap: 1rem;
            }

            .hero h1 {
                font-size: 2rem;
            }

            .hero p {
                font-size: 1rem;
            }

            h2 {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>

    <!-- Header & Navigation -->
    <header>
        <nav>
            <div class="logo">🎨 تولید و تجارت قدیر</div>
            <ul>
                <li><a href="#home">صفحه اصلی</a></li>
                <li><a href="#products">محصولات</a></li>
                <li><a href="#services">خدمات</a></li>
                <li><a href="#about">درباره ما</a></li>
                <li><a href="#contact">تماس با ما</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <h1>شرکت تولید و تجارت قدیر</h1>
        <p>پیشرو در تولید رنگ‌های صنعتی با کیفیت برتر</p>
        <p>تولیدکننده انواع رنگ‌های پلی‌اورتان، اپوکسی، آلکیدی و سایر پوشش‌های صنعتی</p>
        <a href="#products" class="btn">مشاهده محصولات</a>
        <a href="#contact" class="btn">تماس با ما</a>
    </section>

    <!-- About Section -->
    <div class="container">
        <section id="about">
            <h2>درباره شرکت قدیر</h2>
            <p style="text-align: center; font-size: 1.1rem; margin-bottom: 2rem;">
                ما با بیش از سال‌ها تجربه در صنعت رنگ، متخصص در تولید و عرضه انواع رنگ‌های صنعتی هستیم. 
                محصولات ما شامل رنگ‌های پلی‌اورتان، اپوکسی، آلکیدی و سایر پوشش‌های صنعتی با کیفیت و دوام بالا می‌باشد.
            </p>

            <div class="features">
                <div class="feature-box">
                    <h4>✓ کیفیت تضمین شده</h4>
                    <p>تولید با استانداردهای جهانی</p>
                </div>
                <div class="feature-box">
                    <h4>💰 قیمت رقابتی</h4>
                    <p>بهترین قیمت در بازار</p>
                </div>
                <div class="feature-box">
                    <h4>🚚 تحویل سریع</h4>
                    <p>ارسال به سراسر کشور</p>
                </div>
                <div class="feature-box">
                    <h4>🔧 پشتیبانی فنی</h4>
                    <p>مشاوره تخصصی رایگان</p>
                </div>
            </div>
        </section>

        <!-- Products Section -->
        <section id="products">
            <h2>محصولات ما</h2>
            
            <div class="products-grid">
                <!-- Polyurethane -->
                <div class="product-card">
                    <h3>🎨 رنگ‌های پلی‌اورتان</h3>
                    <p><strong>مقاومت فوق‌العاده در برابر سایش و عوامل جوی</strong></p>
                    <h4>کاربردها:</h4>
                    <ul>
                        <li>ماشین‌آلات صنعتی</li>
                        <li>سازه‌های فلزی</li>
                        <li>رنگ خودرو</li>
                        <li>تجهیزات دریایی</li>
                    </ul>
                    <h4>ویژگی‌ها:</h4>
                    <ul>
                        <li>مقاومت بالا در برابر UV</li>
                        <li>براقیت ماندگار</li>
                        <li>انعطاف‌پذیری عالی</li>
                        <li>دوام بیش از ۱۰ سال</li>
                    </ul>
                </div>

                <!-- Epoxy -->
                <div class="product-card">
                    <h3>🛡️ رنگ‌های اپوکسی</h3>
                    <p><strong>چسبندگی استثنایی و مقاومت شیمیایی بالا</strong></p>
                    <h4>کاربردها:</h4>
                    <ul>
                        <li>کف‌پوش کارخانجات</li>
                        <li>مخازن و تانکرها</li>
                        <li>خطوط لوله</li>
                        <li>محیط‌های پتروشیمی</li>
                    </ul>
                    <h4>ویژگی‌ها:</h4>
                    <ul>
                        <li>مقاومت در برابر مواد شیمیایی</li>
                        <li>چسبندگی قوی</li>
                        <li>ضدآب و ضدرطوبت</li>
                        <li>قابل شستشو</li>
                    </ul>
                </div>

                <!-- Alkyd -->
                <div class="product-card">
                    <h3>⚡ رنگ‌های آلکیدی</h3>
                    <p><strong>پوشش‌دهی عالی و قیمت مناسب</strong></p>
                    <h4>کاربردها:</h4>
                    <ul>
                        <li>سازه‌های فلزی</li>
                        <li>درب و پنجره فلزی</li>
                        <li>نرده‌ها و حفاظ‌ها</li>
                        <li>تجهیزات صنعتی</li>
                    </ul>
                    <h4>ویژگی‌ها:</h4>
                    <ul>
                        <li>خشک‌شوندگی سریع</li>
                        <li>پوشش‌دهی بالا</li>
                        <li>مقرون‌به‌صرفه</li>
                        <li>رنگ‌بندی متنوع</li>
                    </ul>
                </div>

                <!-- Other Products -->
                <div class="product-card">
                    <h3>🔥 سایر محصولات</h3>
                    <ul>
                        <li><strong>رنگ‌های ضدزنگ:</strong> محافظت در برابر خوردگی</li>
                        <li><strong>رنگ‌های حرارتی:</strong> مقاوم تا ۶۰۰ درجه</li>
                        <li><strong>رنگ‌های ترافیکی:</strong> خط‌کشی جاده‌ای</li>
                        <li><strong>پرایمرها:</strong> آماده‌سازی سطح</li>
                    </ul>
                </div>
            </div>
        </section>

        <!-- Services Section -->
        <section id="services">
            <h2>خدمات ما</h2>
            
            <div class="features">
                <div class="feature-box">
                    <h4>💡 مشاوره فنی رایگان</h4>
                    <p>کارشناسان ما آماده ارائه بهترین راهکار برای پروژه شما هستند</p>
                </div>
                <div class="feature-box">
                    <h4>🎨 تولید سفارشی</h4>
                    <p>امکان تولید رنگ با رنگ‌بندی و فرمولاسیون دلخواه</p>
                </div>
                <div class="feature-box">
                    <h4>🔬 آزمایش کیفیت</h4>
                    <p>تمامی محصولات تحت آزمایش‌های استاندارد</p>
                </div>
                <div class="feature-box">
                    <h4>📦 ارسال سریع</h4>
                    <p>تحویل به سراسر کشور با بسته‌بندی استاندارد</p>
                </div>
                <div class="feature-box">
                    <h4>🛠️ پشتیبانی پس از فروش</h4>
                    <p>راهنمایی در نحوه اجرا و رفع مشکلات</p>
                </div>
                <div class="feature-box">
                    <h4>📜 گواهینامه‌های معتبر</h4>
                    <p>استاندارد ملی و ISO 9001</p>
                </div>
            </div>
        </section>

        <!-- FAQ Section -->
        <section>
            <h2>سوالات متداول</h2>
            
            <div class="faq-item">
                <h4>❓ آیا امکان سفارش با رنگ دلخواه وجود دارد؟</h4>
                <p>بله، ما امکان تولید رنگ با هر رنگ‌بندی که شما درخواست کنید را داریم.</p>
            </div>

            <div class="faq-item">
                <h4>❓ حداقل سفارش چقدر است؟</h4>
                <p>حداقل سفارش بسته به نوع محصول متفاوت است. لطفاً با واحد فروش تماس بگیرید.</p>
            </div>

            <div class="faq-item">
                <h4>❓ زمان تحویل چقدر است؟</h4>
                <p>معمولاً ۳ تا ۷ روز کاری بسته به حجم سفارش.</p>
            </div>

            <div class="faq-item">
                <h4>❓ آیا ارسال به سراسر کشور دارید؟</h4>
                <p>بله، ما به تمام نقاط کشور ارسال داریم.</p>
            </div>

            <div class="faq-item">
                <h4>❓ آیا مشاوره فنی ارائه می‌دهید؟</h4>
                <p>بله، کارشناسان ما آماده ارائه مشاوره رایگان هستند.</p>
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact">
            <h2>تماس با ما</h2>
            
            <div class="contact-info">
                <div class="contact-box">
                    <h4>📍 دفتر مرکزی</h4>
                    <p>آدرس: [استان، شهر، خیابان، پلاک]</p>
                </div>
                <div class="contact-box">
                    <h4>📞 تلفن تماس</h4>
                    <p>تلفن: [کد - شماره]</p>
                    <p>موبایل: [شماره موبایل]</p>
                </div>
                <div class="contact-box">
                    <h4>📧 ایمیل</h4>
                    <p>info@ghadir-paint.com</p>
                    <p>sales@ghadir-paint.com</p>
                </div>
                <div class="contact-box">
                    <h4>🕐 ساعات کاری</h4>
                    <p>شنبه تا چهارشنبه: ۸-۱۷</p>
                    <p>پنج‌شنبه: ۸-۱۳</p>
                </div>
            </div>

            <div class="contact-form">
                <h3 style="text-align: center;">فرم تماس</h3>
                <form>
                    <div class="form-group">
                        <label>نام و نام خانوادگی:</label>
                        <input type="text" required>
                    </div>
                    <div class="form-group">
                        <label>شماره تماس:</label>
                        <input type="tel" required>
                    </div>
                    <div class="form-group">
                        <label>ایمیل:</label>
                        <input type="email" required>
                    </div>
                    <div class="form-group">
                        <label>موضوع:</label>
                        <select>
                            <option>استعلام قیمت</option>
                            <option>مشاوره فنی</option>
                            <option>همکاری</option>
                            <option>سایر</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>پیام:</label>
                        <textarea required></textarea>
                    </div>
                    <button type="submit">ارسال پیام</button>
                </form>
            </div>
        </section>
    </div>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-section">
                <h4>دسترسی سریع</h4>
                <ul>
                    <li><a href="#home">صفحه اصلی</a></li>
                    <li><a href="#products">محصولات</a></li>
                    <li><a href="#services">خدمات</a></li>
                    <li><a href="#about">درباره ما</a></li>
                    <li><a href="#contact">تماس با ما</a></li>
                </ul>
            </div>
            <div class="footer-section">
                <h4>محصولات</h4>
                <ul>
                    <li><a href="#products">رنگ پلی‌اورتان</a></li>
                    <li><a href="#products">رنگ اپوکسی</a></li>
                    <li><a href="#products">رنگ آلکیدی</a></li>
                    <li><a href="#products">رنگ ضدزنگ</a></li>
                </ul>
            </div>
            <div class="footer-section">
                <h4>تماس با ما</h4>
                <p>📞 تلفن: [شماره تماس]</p>
                <p>📧 ایمیل: info@ghadir-paint.com</p>
                <p>📍 آدرس: [آدرس کوتاه]</p>
            </div>
            <div class="footer-section">
                <h4>شبکه‌های اجتماعی</h4>
                <p>📱 اینستاگرام: @ghadir_paint</p>
                <p>💬 تلگرام: @ghadir_paint</p>
                <p>📞 واتساپ: [شماره]</p>
            </div>
        </div>
        <div class="copyright">
            <p>© ۱۴۰۳ شرکت تولید و تجارت قدیر. تمامی حقوق محفوظ است.</p>
        </div>
    </footer>

</body>
</html>

راهنمای استفاده از کد:
مرحله ۱: ذخیره کد
کد بالا رو کپی کنید
یک فایل جدید با نام index.html بسازید
کد رو داخلش Paste کنید و ذخیره کنید
مرحله ۲: ویرایش اطلاعات
قبل از آپلود، این قسمت‌ها رو با اطلاعات واقعی شرکتتون جایگزین کنید:

[استان، شهر، خیابان، پلاک] → آدرس واقعی
[کد - شماره] → شماره تلفن
[شماره موبایل] → موبایل
info@ghadir-paint.com → ایمیل واقعی
@ghadir_paint → آیدی شبکه‌های اجتماعی
م

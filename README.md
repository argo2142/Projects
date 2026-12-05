<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sam Vimes - Computer Engineering Portfolio</title>
    <style>
        /* --- CSS RESET & VARIABLES --- */
        :root {
            --bg-color: #FFFFFF;
            --text-color-dark: #212121;
            --text-color-grey: #757575;
            --accent-color: #FFC107;
            --font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
            --max-width: 1100px;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: var(--font-family);
            color: var(--text-color-dark);
            background-color: var(--bg-color);
            line-height: 1.6;
        }

        a { text-decoration: none; color: inherit; transition: 0.3s; }
        a:hover { color: var(--accent-color); }

        /* --- UTILITIES --- */
        .container {
            max-width: var(--max-width);
            margin: 0 auto;
            padding: 0 20px;
        }

        .text-center { text-align: center; }

        /* --- HEADER --- */
        /* Top padding reduced by 50% (60px -> 30px)
           Bottom whitespace reduced by 50% (40px padding + 20px margin = 60px -> 20px padding + 10px margin = 30px) */
        header {
            padding: 30px 0 20px;
            margin-bottom: 10px;
        }

        header h1 {
            font-size: 24px;
            font-weight: 700;
            letter-spacing: 3px;
            text-transform: uppercase;
            margin-bottom: 10px;
        }

        header p {
            font-size: 14px;
            color: var(--text-color-grey);
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        /* --- MAIN GRID GALLERY --- */
        .gallery {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            margin-bottom: 80px;
        }

        .gallery-item {
            position: relative;
            overflow: hidden;
            background-color: #f4f4f4;
            aspect-ratio: 4 / 3;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .gallery-item img {
            max-width: 85.41%;
            max-height: 85.41%;
            object-fit: cover;
            transition: transform 0.3s ease-in-out;
        }

        .gallery-item:hover img {
            transform: scale(1.04);
        }

        /* --- FOOTER --- */
        footer {
            max-width: var(--max-width);
            margin: 0 auto 30px;
            padding: 0 20px;
        }

        .footer-bar {
            background-color: #262626;
            color: #FAFAFA;
            padding: 16px 0;
            font-size: 12px;
            letter-spacing: 1px;
        }

        .footer-nav ul {
            list-style: none;
            display: flex;
            justify-content: center;
            gap: 30px;
            text-transform: uppercase;
            font-weight: 600;
        }

        .footer-credit {
            margin-top: 16px;
            font-size: 11px;
            color: var(--text-color-grey);
        }

        /* --- RESPONSIVE ADJUSTMENTS --- */
        @media (max-width: 768px) {
            .gallery {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 480px) {
            .gallery {
                grid-template-columns: 1fr;
            }
            header { padding: 20px 0 10px; }
            .footer-nav ul {
                flex-wrap: wrap;
                gap: 15px;
            }
        }
    </style>
</head>
<body>

    <!-- Header Section -->
    <header class="text-center">
        <div class="container">
            <h1>SAM VIMES</h1>
            <p>Computer Engineering Portfolio</p>
        </div>
    </header>

    <!-- Main Content Grid -->
    <main class="container">
        <section class="gallery">

            <!-- Row 1 -->
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80" alt="Microcontroller and circuit board macro">
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1555664424-778a1e5e1b48?auto=format&fit=crop&w=800&q=80" alt="PCB trace layout design">
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?auto=format&fit=crop&w=800&q=80" alt="IDE code editor and terminal output">
            </div>

            <!-- Row 2 -->
            <div class="gallery-item" style="background-color: #e8d838;">
                <img src="https://images.unsplash.com/photo-1553406830-ef2513450d76?auto=format&fit=crop&w=800&q=80" alt="Assortment of electronic boards and modules">
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1581092160562-40aa08e78837?auto=format&fit=crop&w=800&q=80" alt="Robotic hardware and CAD engineering">
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80" alt="Mobile telemetry UI application">
            </div>

        </section>
    </main>

    <!-- Footer Section -->
    <footer class="text-center">
        <div class="footer-bar">
            <nav class="footer-nav">
                <ul>
                    <li><a href="#portfolio">Portfolio</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="#projects">Projects</a></li>
                    <li><a href="#blog">Blog</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
        <div class="footer-credit">
            <p>&copy; 2026 by Sam Vimes. Powered by <a href="#" style="text-decoration: underline;">HTML/CSS</a></p>
        </div>
    </footer>

</body>
</html>

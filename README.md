
<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
        scroll-behavior: smooth;
    }

    body {
        background: #0a0d0b;
        color: white;
        font-family: Arial, sans-serif;
    }

    /* NAVIGATION */
    nav {
        display: flex;
        gap: 25px;
        padding: 20px 5%;
        position: relative;
        z-index: 10;
    }

    nav a {
        color: white;
        text-decoration: none;
        font-size: 17px;
        transition: 0.3s;
    }

    nav a:hover {
        color: #5fbf8a;
    }

    /* HOME SECTION */
    .home {
        min-height: 550px;
        padding: 100px 8%;
        display: flex;
        align-items: center;
        justify-content: center;
        text-align: center;
    }

    .hero {
        max-width: 700px;
    }

    .hero h1 {
        font-size: 55px;
        color: #5fbf8a;
        margin-bottom: 15px;
    }

    .hero h2 {
        font-size: 25px;
        margin-bottom: 15px;
    }

    .hero p {
        font-size: 18px;
        line-height: 1.6;
        color: #c4d0c9;
    }

    /* GENERAL SECTIONS */
    section {
        padding: 80px 8%;
        text-align: center;
    }

    section h2 {
        font-size: 35px;
        color: #5fbf8a;
        margin-bottom: 25px;
    }

    section p {
        font-size: 18px;
        line-height: 1.7;
        color: #c4d0c9;
    }

    /* CARDS */
    .cards {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 25px;
        margin-top: 30px;
    }

    .card {
        width: 280px;
        min-height: 150px;
        padding: 25px;
        background: #131916;
        border: 1px solid #2f6b4a;
        border-radius: 15px;
        transition: 0.3s;
    }

    .card:hover {
        transform: translateY(-8px);
        border-color: #5fbf8a;
    }

    .card h3 {
        color: #8fd4ae;
        margin-bottom: 15px;
    }

    .card p {
        font-size: 15px;
    }

    footer {
        text-align: center;
        padding: 25px;
        color: #7f9488;
    }

    /* MOBILE DISPLAY */
    @media (max-width: 900px) {
        nav {
            justify-content: center;
            flex-wrap: wrap;
        }

        .home {
            min-height: auto;
            padding: 60px 7%;
        }

        .hero h1 {
            font-size: 38px;
        }

        section {
            padding: 60px 6%;
        }
    }

    /* =================================
       ADDITIONAL MODERN PORTFOLIO DESIGN
    ================================= */

    /* Animated background lighting */
    body {
        background:
            radial-gradient(ellipse at 15% 20%, rgba(55, 160, 105, 0.16), transparent 40%),
            radial-gradient(ellipse at 85% 75%, rgba(40, 120, 80, 0.13), transparent 40%),
            #0a0d0b;
        background-attachment: fixed;
        overflow-x: hidden;
    }

    /* Navigation glass effect */
    nav {
        background: rgba(10, 20, 14, 0.85);
        backdrop-filter: blur(12px);
        -webkit-backdrop-filter: blur(12px);
        border-bottom: 1px solid rgba(95, 191, 138, 0.2);
        position: sticky;
        top: 0;
    }

    nav a {
        position: relative;
        padding: 5px 0;
    }

    nav a::after {
        content: "";
        position: absolute;
        width: 0;
        height: 2px;
        background: #5fbf8a;
        bottom: -5px;
        left: 0;
        transition: 0.3s;
    }

    nav a:hover::after {
        width: 100%;
    }

    /* Hero glow */
    .hero h1 {
        text-shadow: 0 0 25px rgba(95, 191, 138, 0.4);
        animation: floatingGlow 4s ease-in-out infinite;
    }

    .hero h2 {
        animation: fadeIn 1.6s ease;
    }

    .hero p {
        animation: fadeIn 2s ease;
    }

    /* Section heading glow */
    section h2 {
        text-shadow: 0 0 15px rgba(95, 191, 138, 0.25);
    }

    /* Modern glass cards */
    .card {
        position: relative;
        overflow: hidden;
        background: linear-gradient(
            145deg,
            rgba(25, 42, 32, 0.95),
            rgba(13, 22, 17, 0.95)
        );
        box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
    }

    /* Moving card highlight */
    .card::before {
        content: "";
        position: absolute;
        width: 100%;
        height: 3px;
        top: 0;
        left: -100%;
        background: linear-gradient(
            90deg,
            transparent,
            #5fbf8a,
            transparent
        );
        transition: 0.5s;
    }

    .card:hover::before {
        left: 100%;
    }

    .card:hover {
        transform: translateY(-10px) scale(1.03);
        border-color: #5fbf8a;
        box-shadow: 0 12px 35px rgba(55, 180, 110, 0.18);
    }

    /* Card links */
    .card a {
        display: inline-block;
        margin-top: 18px;
        padding: 10px 20px;
        border: 1px solid #5fbf8a;
        border-radius: 25px;
        color: #8fd4ae;
        text-decoration: none;
        transition: 0.3s;
        font-size: 14px;
    }

    .card a:hover {
        background: #5fbf8a;
        color: #07110b;
        box-shadow: 0 0 20px rgba(95, 191, 138, 0.4);
    }

    /* Footer */
    footer {
        border-top: 1px solid rgba(95, 191, 138, 0.2);
        background: rgba(10, 20, 14, 0.7);
    }

    /* Animations */
    @keyframes fadeIn {
        from {
            opacity: 0;
            transform: translateY(20px);
        }

        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    @keyframes floatingGlow {
        0%, 100% {
            transform: translateY(0);
        }

        50% {
            transform: translateY(-15px);
        }
    }

    /* Extra mobile adjustments */
    @media (max-width: 600px) {
        .hero h1 {
            font-size: 35px;
        }

        .hero h2 {
            font-size: 21px;
        }

        .cards {
            gap: 18px;
        }

        .card {
            width: 100%;
            max-width: 350px;
        }

        nav {
            gap: 15px;
        }

        nav a {
            font-size: 14px;
        }
    }
</style>

<!-- =================================
     LABORATORY TASK 4
================================= -->

<section id="labtask4">
    <h2>Laboratory Task 4</h2>

    <p>
        Programming Laboratory - Laboratory Task 4
    </p>

    <div class="cards">

        <div class="card">
            <h3>Laboratory Task 4</h3>

            <p>
                My fourth laboratory activity and programming task.
            </p>

            <a href="LabTask4.pdf" target="_blank">
                View Laboratory Task
            </a>
        </div>

    </div>
</section>

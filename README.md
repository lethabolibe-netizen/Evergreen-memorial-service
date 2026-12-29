
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Evergreen Memorial | Project Overview</title>

<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">

<style>
:root {
    --green: #173b30;
    --dark: #102b23;
    --gold: #b99a62;
    --cream: #f7f5ef;
    --white: #ffffff;
    --muted: #777c75;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    background: var(--cream);
    color: var(--dark);
    font-family: 'DM Sans', sans-serif;
    line-height: 1.8;
}

.hero {
    background: linear-gradient(135deg, #102b23, #244c3c);
    color: white;
    padding: 85px 25px 75px;
    text-align: center;
    border-bottom: 4px solid var(--gold);
}

.eyebrow {
    color: #d7bd8a;
    text-transform: uppercase;
    letter-spacing: 4px;
    font-size: 11px;
    font-weight: 600;
}

.hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(42px, 8vw, 72px);
    font-weight: 500;
    margin: 18px 0 8px;
}

.hero p {
    color: #e3e5df;
    font-size: 15px;
    letter-spacing: 1px;
}

.gold-line {
    width: 65px;
    height: 2px;
    background: var(--gold);
    margin: 28px auto;
}

.container {
    width: min(100% - 40px, 920px);
    margin: 65px auto;
}

.intro {
    text-align: center;
    max-width: 720px;
    margin: 0 auto 65px;
}

.intro h2,
.section-title {
    font-family: 'Playfair Display', serif;
    font-size: 32px;
    font-weight: 500;
    color: var(--green);
    margin-bottom: 18px;
}

.intro p {
    color: var(--muted);
    font-size: 15px;
}

.section {
    margin-bottom: 55px;
}

.section-label {
    color: var(--gold);
    text-transform: uppercase;
    letter-spacing: 3px;
    font-size: 11px;
    font-weight: 700;
    margin-bottom: 8px;
}

.feature-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 18px;
    margin-top: 25px;
}

.feature {
    background: white;
    padding: 27px;
    border: 1px solid #e9e5da;
    border-radius: 4px;
}

.feature h3 {
    font-family: 'Playfair Display', serif;
    color: var(--green);
    font-size: 19px;
    margin-bottom: 9px;
}

.feature p {
    color: var(--muted);
    font-size: 13px;
}

.notice {
    background: #eae8df;
    border-left: 3px solid var(--gold);
    padding: 25px;
    margin-top: 20px;
}

.notice p {
    color: #62675f;
    font-size: 14px;
}

.footer {
    background: var(--dark);
    color: #d8d9d2;
    padding: 35px 20px;
    text-align: center;
    font-size: 12px;
    letter-spacing: 1px;
}

.footer strong {
    display: block;
    color: #d7bd8a;
    font-family: 'Playfair Display', serif;
    font-size: 20px;
    margin-bottom: 8px;
}

@media (max-width: 600px) {
    .hero {
        padding: 65px 20px;
    }

    .container {
        margin: 45px auto;
    }

    .intro h2,
    .section-title {
        font-size: 27px;
    }
}
</style>
</head>

<body>

<header class="hero">
    <div class="eyebrow">A Digital Design Concept</div>
    <h1>Evergreen Memorial</h1>
    <p>Honouring lives. Preserving memories. Offering care.</p>
    <div class="gold-line"></div>
    <p>PROJECT OVERVIEW · 2026</p>
</header>

<main class="container">

    <section class="intro">
        <div class="section-label">Our Concept</div>
        <h2>A Thoughtful Approach to Remembering Lives</h2>
        <p>
            Evergreen Memorial is a fictional funeral parlour
            website concept designed to represent compassion,
            dignity and excellence through a refined digital
            experience. The concept combines timeless visual
            elegance with clear, accessible information.
        </p>
    </section>

    <section class="section">
        <div class="section-label">01 — About the Project</div>
        <h2 class="section-title">A Meaningful Digital Presence</h2>
        <p>
            This project demonstrates how a funeral service
            provider can communicate its values, introduce its
            services and create a welcoming online space for
            families during difficult moments.
        </p>
    </section>

    <section class="section">
        <div class="section-label">02 — Website Features</div>
        <h2 class="section-title">Designed With Purpose</h2>

        <div class="feature-grid">

            <div class="feature">
                <h3>Elegant Design</h3>
                <p>A refined visual identity built around forest green, warm ivory and subtle gold accents.</p>
            </div>

            <div class="feature">
                <h3>Responsive Experience</h3>
                <p>A layout designed to adapt beautifully to mobile phones, tablets and desktop screens.</p>
            </div>

            <div class="feature">
                <h3>Service Presentation</h3>
                <p>Clear sections introducing funeral arrangements, memorial services and family support.</p>
            </div>

            <div class="feature">
                <h3>Accessible Information</h3>
                <p>A structured experience that helps visitors find essential information with ease.</p>
            </div>

        </div>
    </section>

    <section class="section">
        <div class="section-label">03 — Design Philosophy</div>
        <h2 class="section-title">Where Elegance Meets Compassion</h2>
        <p>
            Every design decision reflects the importance of
            trust, sensitivity and professionalism. The visual
            identity is intentionally understated, allowing the
            message of care and remembrance to remain at the
            centre of the experience.
        </p>
    </section>

    <section class="section">
        <div class="section-label">04 — Project Disclaimer</div>
        <h2 class="section-title">A Demonstration Website</h2>

        <div class="notice">
            <p>
                Evergreen Memorial is a fictional brand created
                exclusively for website design demonstration
                purposes. All business details, contact
                information and service descriptions are
                illustrative placeholders and do not represent
                an operating funeral parlour.
            </p>
        </div>
    </section>

</main>

<footer class="footer">
    <strong>Evergreen Memorial</strong>
    A DIGITAL DESIGN CONCEPT · 2026
    <br><br>
    Every farewell deserves care, dignity and meaning.
</footer>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<meta name="theme-color" content="#08070b">

<title>Shuvo & Marina — 09.08.2026</title>

<style>

@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;500;600;700&family=DM+Sans:wght@300;400;500;600&display=swap');

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

html{
    scroll-behavior:smooth;
}

body{
    background:#08070b;
    color:#fff;
    font-family:"DM Sans",sans-serif;
    overflow-x:hidden;
}

/* =========================
   BACKGROUND
========================= */

body:before{
    content:"";
    position:fixed;
    inset:0;
    pointer-events:none;
    z-index:100;
    opacity:.045;

    background-image:
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.8' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}

/* =========================
   SIDE GUARDS
========================= */

.side{
    position:fixed;
    top:0;
    bottom:0;
    width:45px;
    z-index:50;
    pointer-events:none;
}

.side.left{
    left:0;
    border-right:1px solid rgba(255,255,255,.05);
}

.side.right{
    right:0;
    border-left:1px solid rgba(255,255,255,.05);
}

.side:before{
    content:"";
    position:absolute;
    top:50%;
    left:50%;
    width:2px;
    height:100px;
    transform:translate(-50%,-50%);
    background:linear-gradient(
        transparent,
        #d9a6b0,
        transparent
    );
    opacity:.45;
}

.side:after{
    content:"✦";
    position:absolute;
    top:50%;
    left:50%;
    transform:translate(-50%,-50%);
    color:#e8c68c;
    font-size:10px;
}

/* =========================
   LOADER
========================= */

.loader{
    position:fixed;
    inset:0;
    background:#08070b;
    z-index:999;
    display:grid;
    place-items:center;
    transition:1s;
}

.loader.hide{
    opacity:0;
    visibility:hidden;
}

.loader-inner{
    text-align:center;
}

.loader-inner .tiny{
    font-size:9px;
    letter-spacing:5px;
    color:#bfa5aa;
}

.loader-heart{
    font-family:"Cormorant Garamond";
    font-size:80px;
    color:#e8a0ad;
    animation:heartbeat 1.4s infinite;
    margin:15px;
}

/* =========================
   HERO
========================= */

.hero{
    min-height:100svh;
    display:grid;
    place-items:center;
    text-align:center;
    position:relative;
    overflow:hidden;
    background:
    radial-gradient(
        circle at 50% 45%,
        rgba(210,135,153,.16),
        transparent 38%
    ),
    #08070b;
}

.hero-light{
    position:absolute;
    width:500px;
    height:500px;
    border-radius:50%;
    background:rgba(221,145,163,.12);
    filter:blur(100px);
    animation:breath 7s infinite;
}

.hero-content{
    position:relative;
    z-index:3;
    padding:25px;
}

.date{
    color:#d9bc85;
    font-size:10px;
    letter-spacing:6px;
    margin-bottom:25px;
}

.hero h1{
    font-family:"Cormorant Garamond";
    font-weight:400;
    font-size:clamp(70px,16vw,150px);
    line-height:.72;
    letter-spacing:-5px;
}

.hero h1 .amp{
    display:block;
    font-size:.35em;
    color:#c99da7;
    margin:18px 0;
    letter-spacing:0;
}

.hero h1 span{
    color:#e4a4b1;
    font-style:italic;
}

.subtitle{
    margin:35px auto;
    max-width:500px;
    color:#b9a7ac;
    font-size:13px;
    line-height:1.9;
}

.enter{
    padding:15px 30px;
    border-radius:100px;
    border:1px solid rgba(221,191,132,.55);
    color:#fff;
    background:rgba(255,255,255,.04);
    cursor:pointer;
    transition:.4s;
}

.enter:hover{
    transform:translateY(-4px);
    box-shadow:0 15px 50px rgba(220,160,170,.18);
}

.hero-bottom{
    position:absolute;
    bottom:25px;
    font-size:9px;
    letter-spacing:4px;
    color:#76676c;
}

/* =========================
   MAIN
========================= */

#main{
    display:none;
}

section{
    position:relative;
}

.section{
    max-width:1100px;
    margin:auto;
    padding:130px 60px;
}

.label{
    font-size:9px;
    letter-spacing:5px;
    text-transform:uppercase;
    color:#d9bc85;
    margin-bottom:18px;
}

.title{
    font-family:"Cormorant Garamond";
    font-size:clamp(48px,8vw,85px);
    font-weight:400;
    line-height:.9;
    margin-bottom:45px;
}

.title em{
    color:#e4a4b1;
}

/* =========================
   INTRO
========================= */

.intro{
    text-align:center;
    background:
    radial-gradient(
        circle at center,
        rgba(224,154,169,.07),
        transparent 55%
    );
}

.intro-text{
    max-width:650px;
    margin:auto;
    color:#c7b7bb;
    line-height:2;
    font-family:"Cormorant Garamond";
    font-size:25px;
}

/* =========================
   FEATURE PHOTO
========================= */

.feature{
    min-height:100svh;
    display:flex;
    align-items:center;
}

.feature-inner{
    width:100%;
}

.feature-photo{
    width:100%;
    max-height:760px;
    object-fit:cover;
    display:block;
    border-radius:4px;
    box-shadow:
    0 40px 100px rgba(0,0,0,.65);
}

.photo-frame{
    position:relative;
}

.photo-frame:before{
    content:"";
    position:absolute;
    inset:-12px;
    border:1px solid rgba(220,185,130,.22);
    z-index:-1;
}

.photo-frame:after{
    content:"";
    position:absolute;
    inset:0;
    background:
    linear-gradient(
        180deg,
        transparent 60%,
        rgba(0,0,0,.55)
    );
    pointer-events:none;
}

.feature-caption{
    position:absolute;
    bottom:35px;
    left:35px;
    z-index:2;
}

.feature-caption small{
    color:#d8bd86;
    letter-spacing:4px;
    font-size:9px;
}

.feature-caption h2{
    font-family:"Cormorant Garamond";
    font-size:50px;
    font-weight:400;
    margin-top:5px;
}

/* =========================
   INDIVIDUAL MEMORIES
========================= */

.person-section{
    padding-top:100px;
}

.person-header{
    display:flex;
    align-items:end;
    justify-content:space-between;
    margin-bottom:45px;
}

.person-header h2{
    font-family:"Cormorant Garamond";
    font-size:80px;
    font-weight:400;
}

.person-header p{
    color:#817177;
    max-width:300px;
    font-size:11px;
    line-height:1.8;
}

.memory-grid{
    display:grid;
    grid-template-columns:1.2fr .8fr;
    gap:16px;
}

.memory-grid.reverse{
    grid-template-columns:.8fr 1.2fr;
}

.memory-card{
    position:relative;
    overflow:hidden;
    min-height:500px;
    border:1px solid rgba(255,255,255,.09);
    background:#111015;
}

.memory-card.small{
    min-height:500px;
}

.memory-card img{
    width:100%;
    height:100%;
    object-fit:cover;
    display:block;
    transition:
        transform 1.2s cubic-bezier(.2,.8,.2,1),
        filter 1s;
}

.memory-card:hover img{
    transform:scale(1.07);
    filter:brightness(1.08);
}

.memory-card:after{
    content:"";
    position:absolute;
    inset:0;
    background:
    linear-gradient(
        180deg,
        transparent 45%,
        rgba(0,0,0,.7)
    );
    pointer-events:none;
}

.memory-label{
    position:absolute;
    bottom:25px;
    left:25px;
    z-index:2;
}

.memory-label small{
    color:#d9bc85;
    font-size:8px;
    letter-spacing:3px;
}

.memory-label h3{
    font-family:"Cormorant Garamond";
    font-size:36px;
    font-weight:400;
    margin-top:5px;
}

/* =========================
   KOBUL
========================= */

.kobul{
    text-align:center;
    min-height:100svh;
    display:grid;
    place-items:center;
    background:
    radial-gradient(
        circle at center,
        rgba(216,177,120,.10),
        transparent 45%
    );
}

.kobul-inner{
    width:100%;
}

.kobul-photo{
    width:min(850px,100%);
    max-height:700px;
    object-fit:cover;
    margin:auto;
    border-radius:3px;
    box-shadow:
    0 0 0 1px rgba(218,188,132,.18),
    0 40px 120px rgba(0,0,0,.7);
}

.kobul-word{
    margin-top:-20px;
    position:relative;
    z-index:3;
}

.kobul-word h2{
    font-family:"Cormorant Garamond";
    font-size:clamp(70px,13vw,140px);
    font-weight:400;
    line-height:.7;
    color:#f1d8a6;
    text-shadow:0 10px 50px rgba(241,216,166,.15);
}

.kobul-word p{
    margin-top:25px;
    color:#a9979d;
    font-size:11px;
    letter-spacing:3px;
}

/* =========================
   TOGETHER
========================= */

.together{
    text-align:center;
}

.together-intro{
    max-width:650px;
    margin:0 auto 50px;
    color:#a9999e;
    line-height:1.9;
}

.together-grid{
    columns:2;
    column-gap:15px;
}

.together-photo{
    width:100%;
    margin-bottom:15px;
    display:block;
    break-inside:avoid;
    border-radius:3px;
    transition:.7s;
}

.together-photo:hover{
    transform:scale(.985);
    filter:brightness(1.1);
}

/* =========================
   YOU + THEM
========================= */

.you-section{
    text-align:center;
}

.you-card{
    position:relative;
    max-width:850px;
    margin:auto;
}

.you-card img{
    width:100%;
    display:block;
    max-height:750px;
    object-fit:cover;
}

.you-overlay{
    position:absolute;
    inset:0;
    display:flex;
    align-items:end;
    justify-content:center;
    padding:35px;
    background:
    linear-gradient(
        transparent 50%,
        rgba(0,0,0,.75)
    );
}

.you-name{
    font-family:"Cormorant Garamond";
    font-size:clamp(42px,8vw,75px);
    color:#f0c8d0;
    text-shadow:
    0 0 20px rgba(240,200,208,.5),
    0 0 60px rgba(240,200,208,.25);
    animation:nameGlow 2.5s infinite;
}

.you-message{
    max-width:600px;
    margin:30px auto 0;
    color:#a99ba0;
    font-family:"Cormorant Garamond";
    font-size:23px;
}

/* =========================
   MEMORY WALL
========================= */

.wall{
    text-align:center;
}

.wall-grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:10px;
}

.wall-grid img{
    width:100%;
    height:330px;
    object-fit:cover;
    transition:.7s;
}

.wall-grid img:hover{
    transform:translateY(-6px);
    box-shadow:0 25px 50px rgba(0,0,0,.5);
}

/* =========================
   SOFT WORD
========================= */

.soft-word{
    min-height:70svh;
    display:grid;
    place-items:center;
    text-align:center;
    padding:80px 25px;
}

.soft-word h2{
    font-family:"Cormorant Garamond";
    font-size:clamp(55px,10vw,105px);
    font-weight:300;
    line-height:.9;
}

.soft-word h2 span{
    color:#e3a4b0;
    font-style:italic;
}

.soft-word p{
    max-width:500px;
    margin:30px auto 0;
    color:#9c8c91;
    line-height:1.9;
    font-size:12px;
}

/* =========================
   FUTURE MESSAGE
========================= */

.future{
    text-align:center;
    min-height:80svh;
    display:grid;
    place-items:center;
    background:
    radial-gradient(
        circle at center,
        rgba(215,170,185,.07),
        transparent 50%
    );
}

.future-card{
    max-width:700px;
    padding:55px 35px;
    border:1px solid rgba(255,255,255,.1);
    background:rgba(255,255,255,.025);
}

.future-card h2{
    font-family:"Cormorant Garamond";
    font-size:55px;
    font-weight:400;
    margin-bottom:25px;
}

.future-card p{
    font-family:"Cormorant Garamond";
    font-size:23px;
    line-height:1.6;
    color:#c7b9bd;
}

/* =========================
   FINAL
========================= */

.final{
    min-height:100svh;
    display:grid;
    place-items:center;
    text-align:center;
    position:relative;
    overflow:hidden;
}

.final-light{
    position:absolute;
    width:600px;
    height:600px;
    border-radius:50%;
    background:rgba(223,145,164,.12);
    filter:blur(110px);
}

.final-content{
    position:relative;
    z-index:2;
}

.final-date{
    color:#d8ba80;
    letter-spacing:6px;
    font-size:10px;
}

.final h2{
    font-family:"Cormorant Garamond";
    font-size:clamp(60px,12vw,120px);
    font-weight:300;
    line-height:.8;
    margin:30px 0;
}

.final h2 span{
    color:#e4a4b1;
    font-style:italic;
}

.final-heart{
    font-size:60px;
    color:#e3a4b0;
    animation:heartbeat 1.5s infinite;
}

.final-small{
    color:#817278;
    font-size:11px;
    margin-top:30px;
    letter-spacing:2px;
}

/* =========================
   MUSIC
========================= */

.music{
    position:fixed;
    right:20px;
    bottom:20px;
    width:48px;
    height:48px;
    border-radius:50%;
    display:none;
    place-items:center;
    z-index:200;
    border:1px solid rgba(220,190,130,.4);
    background:rgba(15,10,13,.8);
    backdrop-filter:blur(10px);
    color:#dfc18b;
    cursor:pointer;
}

/* =========================
   PETALS
========================= */

.petal{
    position:fixed;
    top:-30px;
    z-index:150;
    pointer-events:none;
    font-size:15px;
    animation:fall linear forwards;
}

/* =========================
   ANIMATION
========================= */

@keyframes heartbeat{
    50%{
        transform:scale(1.12);
    }
}

@keyframes breath{
    50%{
        transform:scale(1.25);
        opacity:.6;
    }
}

@keyframes fall{
    to{
        transform:
        translate3d(var(--x),110vh,0)
        rotate(600deg);
        opacity:0;
    }
}

@keyframes nameGlow{
    50%{
        text-shadow:
        0 0 30px rgba(240,200,208,.8),
        0 0 80px rgba(240,200,208,.35);
    }
}

/* =========================
   MOBILE
========================= */

@media(max-width:700px){

    .side{
        width:18px;
    }

    .section{
        padding:90px 25px;
    }

    .hero h1{
        letter-spacing:-3px;
    }

    .memory-grid,
    .memory-grid.reverse{
        grid-template-columns:1fr;
    }

    .memory-card,
    .memory-card.small{
        min-height:430px;
    }

    .person-header{
        display:block;
    }

    .person-header h2{
        font-size:65px;
    }

    .person-header p{
        margin-top:15px;
    }

    .together-grid{
        columns:1;
    }

    .wall-grid{
        grid-template-columns:1fr 1fr;
    }

    .wall-grid img{
        height:240px;
    }

    .kobul-word h2{
        font-size:90px;
    }

    .future-card{
        padding:40px 25px;
    }

    .future-card h2{
        font-size:45px;
    }

    .future-card p{
        font-size:21px;
    }

}

</style>
</head>


<body>

<!-- SIDE DECORATION -->

<div class="side left"></div>
<div class="side right"></div>


<!-- LOADER -->

<div class="loader" id="loader">

    <div class="loader-inner">

        <div class="tiny">
            A MEMORY IS ABOUT TO BEGIN
        </div>

        <div class="loader-heart">
            ♥
        </div>

        <div class="tiny">
            SHUVO × MARINA
        </div>

    </div>

</div>


<!-- ==========================================
     HERO
========================================== -->

<section class="hero">

    <div class="hero-light"></div>

    <div class="hero-content">

        <div class="date">
            09 • 08 • 2026
        </div>

        <h1>

            <span>Shuvo</span>

            <span class="amp">
                &
            </span>

            <span>Marina</span>

        </h1>

        <p class="subtitle">

            Some days pass.

            <br>

            Some moments become memories.

            <br><br>

            <em>
                This is one of those moments.
            </em>

        </p>

        <button class="enter" onclick="openMemory()">

            Begin their story ✦

        </button>

    </div>

    <div class="hero-bottom">
        A DAY TO REMEMBER
    </div>

</section>


<!-- ==========================================
     MAIN
========================================== -->

<main id="main">


<!-- ==========================================
     INTRO
========================================== -->

<section class="section intro">

    <div class="label">
        09 August 2026
    </div>

    <h2 class="title">
        And suddenly,<br>
        <em>forever</em> had a date.
    </h2>

    <p class="intro-text">

        This isn't just a collection of photographs.

        <br><br>

        These are little pieces of a day
        that will never happen exactly the same way again.

        <br><br>

        The smiles.
        The silence.
        The nervousness.
        The “Kobul”.

        <br><br>

        And two people beginning
        a completely new chapter together.

    </p>

</section>


<!-- ==========================================
     KOBUL FEATURE
========================================== -->

<section class="section kobul">

    <div class="kobul-inner">

        <div class="label">
            The moment everything changed
        </div>

        <!-- ✏️ CHANGE PHOTO -->

        <img
            class="kobul-photo"
            src="kobul.jpg"
            alt="Shuvo and Marina Kobul moment"
        >

        <div class="kobul-word">

            <h2>
                Kobul.
            </h2>

            <p>
                ONE WORD • A LIFETIME
            </p>

        </div>

    </div>

</section>


<!-- ==========================================
     SHUVO
========================================== -->

<section class="section person-section">

    <div class="person-header">

        <div>

            <div class="label">
                The groom
            </div>

            <h2>
                Shuvo
            </h2>

        </div>

        <p>

            Before becoming someone's husband,
            he was simply Shuvo.

            <br><br>

            A few moments from his side
            of the story.

        </p>

    </div>


    <div class="memory-grid">

        <div class="memory-card">

            <!-- ✏️ CHANGE PHOTO -->

            <img
                src="shuvo1.jpg"
                alt="Shuvo"
            >

            <div class="memory-label">

                <small>
                    A MOMENT
                </small>

                <h3>
                    The groom
                </h3>

            </div>

        </div>


        <div class="memory-card small">

            <!-- ✏️ CHANGE PHOTO -->

            <img
                src="shuvo2.jpg"
                alt="Shuvo memory"
            >

            <div class="memory-label">

                <small>
                    BEFORE FOREVER
                </small>

                <h3>
                    Just Shuvo.
                </h3>

            </div>

        </div>

    </div>

</section>


<!-- ==========================================
     MARINA
========================================== -->

<section class="section person-section">

    <div class="person-header">

        <div>

            <div class="label">
                The bride
            </div>

            <h2>
                Marina
            </h2>

        </div>

        <p>

            And then there was Marina.

            <br><br>

            A few photographs can never
            tell the whole story,
            but they can keep a feeling alive.

        </p>

    </div>


    <div class="memory-grid reverse">

        <div class="memory-card small">

            <!-- ✏️ CHANGE PHOTO -->

            <img
                src="marina1.jpg"
                alt="Marina"
            >

            <div class="memory-label">

                <small>
                    HER MOMENT
                </small>

                <h3>
                    Marina.
                </h3>

            </div>

        </div>


        <div class="memory-card">

            <!-- ✏️ CHANGE PHOTO -->

            <img
                src="marina2.jpg"
                alt="Marina memory"
            >

            <div class="memory-label">

                <small>
                    A BEAUTIFUL BEGINNING
                </small>

                <h3>
                    The bride.
                </h3>

            </div>

        </div>

    

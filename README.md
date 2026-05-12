<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AK Piano Official</title>

<link rel="icon" type="image/png" href="AK_Piano_Circle_Transparent.webp">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    scroll-behavior:smooth;
}

body{
    font-family:'Poppins',sans-serif;
    background:#020202;
    color:white;
    overflow-x:hidden;
    position:relative;
}

body::before{
    content:"";
    position:fixed;
    inset:0;
    background:
    radial-gradient(circle at center, rgba(255,255,255,0.08), transparent 60%),
    linear-gradient(to bottom,#000000,#05070d,#000000);
    z-index:-3;
}

body::after{
    content:"";
    position:fixed;
    inset:0;
    background-image:
    linear-gradient(rgba(255,255,255,0.02) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,0.02) 1px, transparent 1px);
    background-size:90px 90px;
    opacity:0.08;
    z-index:-2;
}

@keyframes gridMove{
    from{
        transform:translateY(0px);
    }
    to{
        transform:translateY(60px);
    }
}


.glitch-overlay{
    position:fixed;
    inset:0;
    pointer-events:none;
    background:repeating-linear-gradient(
        to bottom,
        rgba(255,255,255,0.015),
        rgba(255,255,255,0.015) 1px,
        transparent 1px,
        transparent 4px
    );
    z-index:9999;
    opacity:0.05;
}

@keyframes glitchFlicker{
    0%{transform:translateX(0px)}
    20%{transform:translateX(-1px)}
    40%{transform:translateX(1px)}
    60%{transform:translateX(-1px)}
    80%{transform:translateX(1px)}
    100%{transform:translateX(0px)}
}

/* ===== Header ===== */
header{
    position:fixed;
    top:0;
    width:100%;
    z-index:1000;
    background:rgba(0,0,0,0.82);
    background:rgba(0,0,0,0.45);
    border-bottom:1px solid rgba(255,255,255,0.08);
}

.header-container{
    max-width:1400px;
    margin:auto;
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:18px 30px;
}

.logo{
    font-size:2rem;
    font-weight:800;
    letter-spacing:6px;
    position:relative;
    color:white;
    text-transform:uppercase;
    animation:logoGlitch 8s infinite;
}

@keyframes logoGlitch{
    0%,100%{
        text-shadow:
        0 0 5px white,
        0 0 15px white;
    }
    20%{
        text-shadow:
        -2px 0 red,
        2px 0 cyan;
    }
    40%{
        text-shadow:
        2px 0 red,
        -2px 0 cyan;
    }
    60%{
        text-shadow:
        0 0 10px white;
    }
}

nav{
    display:flex;
    gap:35px;
}

nav a{
    text-decoration:none;
    color:#d9d9d9;
    font-size:0.95rem;
    letter-spacing:1px;
    transition:0.3s;
    position:relative;
}

nav a::after{
    content:"";
    position:absolute;
    left:0;
    bottom:-8px;
    width:0;
    height:2px;
    background:white;
    transition:0.3s;
}

nav a:hover::after{
    width:100%;
}

nav a:hover{
    color:white;
}

.hero{
    height:100vh;
    position:relative;
    display:flex;
    align-items:center;
    justify-content:center;
    overflow:hidden;
}

.hero img{
    position:absolute;
    width:100%;
    height:100%;
    object-fit:cover;
    filter:brightness(0.55);
}

.hero::after{
    content:"";
    position:absolute;
    inset:0;
    background:linear-gradient(to bottom, rgba(0,0,0,0.15), rgba(0,0,0,0.8));
}

.hero-content{
    position:relative;
    z-index:5;
    text-align:center;
    padding:20px;
}

.hero-content h1{
    font-size:6rem;
    font-weight:800;
    letter-spacing:12px;
    margin-bottom:20px;
    animation:mainGlitch 7s infinite;
}

@keyframes mainGlitch{
    0%,100%{
        transform:translate(0);
        text-shadow:0 0 20px rgba(255,255,255,0.5);
    }
    20%{
        transform:translate(-2px,2px);
        text-shadow:-3px 0 red,3px 0 cyan;
    }
    40%{
        transform:translate(2px,-2px);
        text-shadow:3px 0 red,-3px 0 cyan;
    }
    60%{
        transform:translate(-1px,1px);
    }
}

.hero-content p{
    font-size:1.2rem;
    color:#d9d9d9;
    margin-bottom:40px;
}

.youtube-btn{
    display:inline-block;
    padding:15px 35px;
    border:1px solid rgba(255,255,255,0.25);
    text-decoration:none;
    color:white;
    background:rgba(255,255,255,0.04);
    background:rgba(255,255,255,0.05);
    border-radius:50px;
    transition:0.4s;
    letter-spacing:1px;
}

.youtube-btn:hover{
    transform:translateY(-6px);
    background:white;
    color:black;
    box-shadow:0 0 12px rgba(255,255,255,0.2);
}


section{
    max-width:1200px;
    margin:auto;
    padding:120px 30px;
}

.section-box{
    background:rgba(255,255,255,0.04);
    border:1px solid rgba(255,255,255,0.08);
    background:rgba(255,255,255,0.04);
    padding:60px;
    border-radius:30px;
    transition:0.4s;
}

.section-box:hover{
    transform:translateY(-8px);
    border-color:rgba(255,255,255,0.18);
}

section h2{
    font-size:3rem;
    margin-bottom:30px;
    letter-spacing:3px;
}

section p{
    line-height:1.9;
    color:#cfcfcf;
    font-size:1.1rem;
}


.video-list{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
    gap:25px;
    margin-top:40px;
}

.video-card{
    background:rgba(255,255,255,0.03);
    border:1px solid rgba(255,255,255,0.08);
    border-radius:20px;
    padding:30px;
    transition:0.4s;
    position:relative;
    overflow:hidden;
}

.video-card::before{
    content:"";
    position:absolute;
    top:0;
    left:-100%;
    width:100%;
    height:100%;
    background:linear-gradient(90deg,transparent,rgba(255,255,255,0.08),transparent);
    transition:0.8s;
}

.video-card:hover::before{
    left:100%;
}

.video-card:hover{
    transform:translateY(-10px);
}

.video-card h3{
    margin-bottom:12px;
}

.video-card p{
    font-size:0.95rem;
}


footer{
    text-align:center;
    padding:50px 20px;
    border-top:1px solid rgba(255,255,255,0.08);
    background:black;
}

footer p{
    color:#999;
    margin:10px 0;
}

footer a{
    color:white;
    text-decoration:none;
}


@media(max-width:900px){

.hero-content h1{
    font-size:3rem;
    letter-spacing:5px;
}

.header-container{
    flex-direction:column;
    gap:15px;
}

nav{
    gap:18px;
    flex-wrap:wrap;
    justify-content:center;
}

.section-box{
    padding:35px;
}

section h2{
    font-size:2rem;
}

}

</style>
</head>

<body>

<div class="glitch-overlay"></div>

<header>
    <div class="header-container">

        <div class="logo">AK PIANO</div>

        <nav>
            <a href="#home">HOME</a>
            <a href="#about">ABOUT</a>
            <a href="#videos">VIDEOS</a>
        </nav>

    </div>
</header>

<section class="hero" id="home">

    <img src="AK_Piano_Banner_2048x1152_Fixed.jpg" alt="AK Piano Banner">

    <div class="hero-content">
        <h1>AK PIANO</h1>
        <p>Dark cinematic piano performances, nostalgic music, and emotional covers.</p>

        <a href="https://www.youtube.com/channel/UCsDT6PkFGowCyAs8XLMNA_Q" target="_blank" class="youtube-btn">
            ENTER THE CHANNEL
        </a>
    </div>

</section>

<section id="about">

    <div class="section-box">

        <h2>ABOUT ME</h2>

        <p>
            I'm a 14-year-old pianist passionate about emotional and nostalgic piano music.
            AK Piano is built around cinematic atmosphere, dark aesthetics, and expressive performances.
            Here you'll find piano covers, emotional themes, practice sessions, and worldwide famous pieces reimagined with my style.
        </p>

    </div>

</section>

<section id="videos">

    <div class="section-box">

        <h2>UPCOMING VIDEOS</h2>

        <div class="video-list">

            <div class="video-card">
                <h3>First Piano Performance</h3>
                <p>A cinematic live performance introducing AK Piano officially.</p>
            </div>

            <div class="video-card">
                <h3>Nostalgic Movie Themes</h3>
                <p>Emotional piano covers inspired by legendary movies and memories.</p>
            </div>

            <div class="video-card">
                <h3>Beginner Piano Tips</h3>
                <p>Helpful lessons and techniques for beginner pianists.</p>
            </div>

            <div class="video-card">
                <h3>Midnight Piano Sessions</h3>
                <p>Dark atmospheric piano recordings with cinematic visuals.</p>
            </div>

        </div>

    </div>

</section>

<footer>

    <p>© 2026 AK Piano. All Rights Reserved.</p>
    <p>Contact: <a href="mailto:Adampiano9@gmail.com">Adampiano9@gmail.com</a></p>

</footer>

</body>
</html>

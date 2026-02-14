<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Для тебя 💗</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body {
    font-family: 'Poppins', sans-serif;
    background: linear-gradient(135deg, #f8c8dc, #f3d5c0, #fff8f6);
    color: #5c3a3a;
    text-align: center;
    min-height: 100vh;
    padding: 0 20px;
}

section {
    padding: 100px 0;
}

h1 { font-size: 42px; margin-bottom: 20px; }
h2 { margin-bottom: 15px; }
p { font-size: 18px; max-width: 600px; margin: 0 auto 20px; }

button {
    background: #f8c8dc;
    border: none;
    padding: 15px 35px;
    border-radius: 30px;
    font-size: 18px;
    cursor: pointer;
    transition: 0.3s;
}

button:hover { background: #f3d5c0; transform: scale(1.05); }

.fade-section { opacity: 0; transform: translateY(40px); transition: all 1s ease; }
.fade-section.show { opacity: 1; transform: translateY(0); }
</style>
</head>
<body>

<section class="fade-section">
    <h1>С Днём Святого Валентина 💕</h1>
    <p>Ты делаешь мой мир красивее.</p>
</section>

<section class="fade-section">
    <h2>Наша история</h2>
    <p>С того момента, как мы начали общаться, всё стало теплее и ярче.</p>
</section>

<section class="fade-section">
    <h2>Для тебя 💗</h2>
    <button id="loveBtn">Нажми</button>
    <p id="loveText"></p>
</section>

<script>
document.addEventListener("DOMContentLoaded", function () {
    const sections = document.querySelectorAll(".fade-section");

    function revealSections() {
        sections.forEach(section => {
            const top = section.getBoundingClientRect().top;
            if(top < window.innerHeight - 100) section.classList.add("show");
        });
    }

    revealSections();
    window.addEventListener("scroll", revealSections);

    document.getElementById("loveBtn").addEventListener("click", function() {
        document.getElementById("loveText").innerHTML = "Ты самый важный человек для меня 💗";
    });
});
</script>

</body>
</html>

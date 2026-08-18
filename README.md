<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Typing Master - Tezlikni Sinang</title>
    <style>
        :root {
            --bg-color: #1e1e2e;
            --text-color: #cdd6f4;
            --accent-color: #f5c2e7;
            --correct-color: #a6e3a1;
            --wrong-color: #f38ba8;
            --stats-bg: #313244;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
        }

        .container {
            width: 80%;
            max-width: 800px;
            text-align: center;
        }

        h1 { color: var(--accent-color); margin-bottom: 20px; }

        .stats-container {
            display: flex;
            justify-content: space-around;
            background: var(--stats-bg);
            padding: 20px;
            border-radius: 15px;
            margin-bottom: 30px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
        }

        .stat-box { font-size: 1.2rem; }
        .stat-value {
            display: block;
            font-size: 2rem;
            font-weight: bold;
            color: var(--accent-color);
        }

        #text-display {
            font-size: 1.5rem;
            line-height: 1.6;
            margin-bottom: 20px;
            padding: 20px;
            background: rgba(255,255,255,0.05);
            border-radius: 10px;
            text-align: left;
            user-select: none;
            letter-spacing: 1px;
        }

        .input-area {
            width: 100%;
            padding: 15px;
            font-size: 1.2rem;
            background: #45475a;
            border: 2px solid transparent;
            border-radius: 10px;
            color: white;
            outline: none;
            transition: 0.3s;
        }

        .input-area:focus { border-color: var(--accent-color); }

        /* Matn ranglari */
        .correct { color: var(--correct-color); }
        .incorrect { color: var(--wrong-color); text-decoration: underline; }
        .current { border-left: 2px solid var(--accent-color); background: rgba(245, 194, 231, 0.2); }

        .btn-restart {
            margin-top: 20px;
            padding: 10px 25px;
            background: var(--accent-color);
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
            color: #11111b;
        }

        .btn-restart:hover { opacity: 0.8; }
    </style>
</head>
<body>

<div class="container">
    <h1>Typing Master</h1>

    <div class="stats-container">
        <div class="stat-box">Tezlik (WPM) <span id="wpm" class="stat-value">0</span></div>
        <div class="stat-box">Aniqlik (%) <span id="accuracy" class="stat-value">100</span></div>
        <div class="stat-box">Xatolar <span id="errors" class="stat-value">0</span></div>
        <div class="stat-box">Vaqt <span id="timer" class="stat-value">60</span></div>
    </div>

    <div id="text-display"></div>
    <input type="text" class="input-area" id="input-field" placeholder="Yozishni boshlang..." autofocus>
    
    <button class="btn-restart" onclick="initGame()">Yangi o'yin</button>
</div>

<script>
    const quotes = [
        "Pifagor teoremasiga ko'ra to'g'ri burchakli uchburchakning gipotenuzasi kvadratiga teng.",
        "Dasturlashni o'rganish sabr va tinimsiz mehnat talab qiladigan jarayon hisoblanadi.",
        "Python tili bugungi kunda sun'iy intellekt va ma'lumotlar tahlili uchun eng yaxshi tanlovdir.",
        "O'zbekiston kelajagi bilimli va izlanuvchan yoshlar qo'lida ekanligi shubhasizdir.",
        "HTML va CSS yordamida chiroyli veb sahifalar yaratish juda qiziqarli mashg'ulot."
    ];

    let timer = 60;
    let timeLeft = timer;
    let charIndex = 0;
    let errors = 0;
    let isTyping = false;
    let timerInterval;

    const textDisplay = document.getElementById('text-display');
    const inputField = document.getElementById('input-field');
    const wpmTag = document.getElementById('wpm');
    const errorTag = document.getElementById('errors');
    const accuracyTag = document.getElementById('accuracy');
    const timerTag = document.getElementById('timer');

    function loadQuote() {
        const randomIndex = Math.floor(Math.random() * quotes.length);
        textDisplay.innerHTML = "";
        quotes[randomIndex].split("").forEach(char => {
            let span = `<span>${char}</span>`;
            textDisplay.innerHTML += span;
        });
        textDisplay.querySelectorAll("span")[0].classList.add("current");
    }

    function initTyping() {
        const characters = textDisplay.querySelectorAll("span");
        let typedChar = inputField.value.split("")[charIndex];

        if (timeLeft > 0 && charIndex < characters.length) {
            if (!isTyping) {
                timerInterval = setInterval(updateTimer, 1000);
                isTyping = true;
            }

            if (typedChar == null) { // Backspace bosilganda
                if (charIndex > 0) {
                    charIndex--;
                    if (characters[charIndex].classList.contains("incorrect")) errors--;
                    characters[charIndex].classList.remove("correct", "incorrect");
                }
            } else {
                if (characters[charIndex].innerText === typedChar) {
                    characters[charIndex].classList.add("correct");
                } else {
                    errors++;
                    characters[charIndex].classList.add("incorrect");
                }
                charIndex++;
            }

            characters.forEach(span => span.classList.remove("current"));
            if(charIndex < characters.length) characters[charIndex].classList.add("current");

            // Hisob-kitoblar
            let wpm = Math.round(((charIndex - errors) / 5) / ((timer - timeLeft) / 60));
            wpm = wpm < 0 || !wpm || wpm === Infinity ? 0 : wpm;
            
            let accuracy = Math.round(((charIndex - errors) / charIndex) * 100);
            accuracy = accuracy < 0 || !accuracy ? 100 : accuracy;

            wpmTag.innerText = wpm;
            errorTag.innerText = errors;
            accuracyTag.innerText = accuracy;
        } else {
            clearInterval(timerInterval);
            inputField.value = "";
        }
    }

    function updateTimer() {
        if (timeLeft > 0) {
            timeLeft--;
            timerTag.innerText = timeLeft;
        } else {
            clearInterval(timerInterval);
        }
    }

    function initGame() {
        loadQuote();
        clearInterval(timerInterval);
        timeLeft = timer;
        charIndex = errors = 0;
        isTyping = false;
        inputField.value = "";
        timerTag.innerText = timeLeft;
        wpmTag.innerText = 0;
        errorTag.innerText = 0;
        accuracyTag.innerText = 100;
    }

    inputField.addEventListener("input", initTyping);
    window.onload = loadQuote;
</script>

</body>
</html>

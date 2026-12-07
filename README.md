Jakub Hiža
Vianočná úloha - zvonce

<!DOCTYPE html>
<html lang="sk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: #E6F8F6;
    font-family: Arial, sans-serif;
}

.container {
    width: min(90vw, 450px);
    text-align: center;
}

h2 {
    color: #333;
    margin-bottom: 10px;
}

p {
    color: #555;
    margin-bottom: 20px;
}

.grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
}

.square {
    aspect-ratio: 1 / 1;
    border: 3px solid transparent;
    border-radius: 12px;
    cursor: pointer;
    font-size: 24px;
    color: white;
    transition: transform 0.1s, border 0.1s;
    touch-action: manipulation;
}

.square:active {
    transform: scale(0.92);
}

.square.selected {
    border: 4px solid white;
    box-shadow: 0 0 0 3px #333;
}

.square:nth-child(1) { background: #FF0000; }
.square:nth-child(2) { background: #DC143C; }
.square:nth-child(3) { background: #8B0000; }
.square:nth-child(4) { background: #008000; }
.square:nth-child(5) { background: #228B22; }
.square:nth-child(6) { background: #32CD32; }
.square:nth-child(7) { background: #FFD700; }
.square:nth-child(8) { background: #D4AF37; }
.square:nth-child(9) { background: #CFB53B; }

#permissionButton {
    margin-top: 25px;
    padding: 12px 20px;
    border: none;
    border-radius: 8px;
    background: #333;
    color: white;
    font-size: 16px;
    cursor: pointer;
}

#status {
    margin-top: 15px;
    font-size: 14px;
    color: #333;
}
</style>
</head>

<body>

<div class="container">

    <h2>🎄 Vianočné zvončeky 🔔</h2>
    <p>Vyber si zvonček alebo flickni mobilom.</p>

    <div class="grid">
        <button class="square" onclick="selectTone(523.25, this)">1</button>
        <button class="square" onclick="selectTone(587.33, this)">2</button>
        <button class="square" onclick="selectTone(659.25, this)">3</button>
        <button class="square" onclick="selectTone(698.46, this)">4</button>
        <button class="square" onclick="selectTone(783.99, this)">5</button>
        <button class="square" onclick="selectTone(880.00, this)">6</button>
        <button class="square" onclick="selectTone(987.77, this)">7</button>
        <button class="square" onclick="selectTone(1046.50, this)">8</button>
        <button class="square" onclick="selectTone(1174.66, this)">9</button>
    </div>

    <button id="permissionButton" onclick="enableMotion()">
        🔔 Povoliť flick
    </button>

    <p id="status">Vyber si vianočný zvonček.</p>

</div>

<script>

let audio;
let selectedFrequency = 523.25;
let lastFlick = 0;
let motionEnabled = false;

// Spustenie zvuku
function initAudio() {
    if (!audio) {
        audio = new (window.AudioContext ||
                     window.webkitAudioContext)();
    }

    if (audio.state === "suspended") {
        audio.resume();
    }
}

// Vianočný kovový zvonček
function playTone(frequency) {

    initAudio();

    const now = audio.currentTime;

    // Viac harmonických zložiek vytvorí zvuk zvončeka
    const partials = [
        { ratio: 1, volume: 0.35 },
        { ratio: 2.4, volume: 0.18 },
        { ratio: 3.2, volume: 0.12 },
        { ratio: 4.7, volume: 0.07 },
        { ratio: 6.1, volume: 0.035 }
    ];

    partials.forEach(partial => {

        const oscillator = audio.createOscillator();
        const gain = audio.createGain();

        oscillator.type = "sine";

        oscillator.frequency.setValueAtTime(
            frequency * partial.ratio,
            now
        );

        gain.gain.setValueAtTime(
            0.001,
            now
        );

        gain.gain.linearRampToValueAtTime(
            partial.volume,
            now + 0.005
        );

        gain.gain.exponentialRampToValueAtTime(
            0.001,
            now + 2.2
        );

        oscillator.connect(gain);
        gain.connect(audio.destination);

        oscillator.start(now);
        oscillator.stop(now + 2.2);
    });
}

// Výber zvončeka
function selectTone(frequency, button) {

    selectedFrequency = frequency;

    document.querySelectorAll(".square").forEach(square => {
        square.classList.remove("selected");
    });

    button.classList.add("selected");

    playTone(selectedFrequency);

    document.getElementById("status").textContent =
        "Zvonček číslo " + button.textContent;
}

// Povolenie pohybového senzora
async function enableMotion() {

    if (typeof DeviceMotionEvent === "undefined") {

        document.getElementById("status").textContent =
            "Tento prehliadač nepodporuje pohybový senzor.";

        return;
    }

    initAudio();

    if (typeof DeviceMotionEvent.requestPermission ===
        "function") {

        try {

            const permission =
                await DeviceMotionEvent.requestPermission();

            if (permission !== "granted") {

                document.getElementById("status").textContent =
                    "Prístup k pohybu nebol povolený.";

                return;
            }

        } catch (error) {

            document.getElementById("status").textContent =
                "Nepodarilo sa povoliť pohyb.";

            return;
        }
    }

    if (!motionEnabled) {
        window.addEventListener("devicemotion", detectFlick);
        motionEnabled = true;
    }

    document.getElementById("permissionButton").textContent =
        "🔔 Flick je zapnutý";

    document.getElementById("status").textContent =
        "Flickni mobilom a zaznie vianočný zvonček.";
}

// Detekcia prudkého pohybu
function detectFlick(event) {

    if (!motionEnabled) return;

    const acceleration = event.accelerationIncludingGravity;

    if (!acceleration) return;

    const x = acceleration.x || 0;
    const y = acceleration.y || 0;
    const z = acceleration.z || 0;

    const strength = Math.sqrt(
        x * x + y * y + z * z
    );

    const threshold = 18;

    const now = Date.now();

    if (strength > threshold && now - lastFlick > 700) {

        lastFlick = now;

        playTone(selectedFrequency);
    }
}

</script>

</body>
</html>

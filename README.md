Jakub Hiža
Vianočná úloha - zvonce

<!DOCTYPE html>
<html lang="sk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Flick Tones</title>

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
        }
    </style>
</head>

<body>

    <div class="container">

        <h2>Flick Tones</h2>
        <p>Vyber tón a flickni mobilom.</p>

        <div class="grid">
            <button class="square" onclick="selectTone(261.63, this)">1</button>
            <button class="square" onclick="selectTone(293.66, this)">2</button>
            <button class="square" onclick="selectTone(329.63, this)">3</button>
            <button class="square" onclick="selectTone(349.23, this)">4</button>
            <button class="square" onclick="selectTone(392.00, this)">5</button>
            <button class="square" onclick="selectTone(440.00, this)">6</button>
            <button class="square" onclick="selectTone(493.88, this)">7</button>
            <button class="square" onclick="selectTone(523.25, this)">8</button>
            <button class="square" onclick="selectTone(587.33, this)">9</button>
        </div>

        <button id="permissionButton" onclick="enableMotion()">
            Povoliť flick
        </button>

        <p id="status">Vyber si tón.</p>

    </div>

    <script>
        const audio = new (window.AudioContext ||
                           window.webkitAudioContext)();

        let selectedFrequency = 261.63;
        let lastFlick = 0;
        let motionEnabled = false;

        // Prehrávanie tónu
        function playTone(frequency) {
            if (audio.state === "suspended") {
                audio.resume();
            }

            const oscillator = audio.createOscillator();
            const gain = audio.createGain();

            oscillator.type = "sine";
            oscillator.frequency.value = frequency;

            gain.gain.setValueAtTime(0.3, audio.currentTime);

            gain.gain.exponentialRampToValueAtTime(
                0.001,
                audio.currentTime + 0.5
            );

            oscillator.connect(gain);
            gain.connect(audio.destination);

            oscillator.start();
            oscillator.stop(audio.currentTime + 0.5);
        }

        // Výber tónu
        function selectTone(frequency, button) {
            selectedFrequency = frequency;

            document.querySelectorAll(".square").forEach(square => {
                square.classList.remove("selected");
            });

            button.classList.add("selected");

            playTone(selectedFrequency);

            document.getElementById("status").textContent =
                "Vybraný tón: " + button.textContent;
        }

        // Povolenie pohybového senzora
        async function enableMotion() {
            if (typeof DeviceMotionEvent === "undefined") {
                document.getElementById("status").textContent =
                    "Tento prehliadač nepodporuje pohybový senzor.";
                return;
            }

            // iPhone vyžaduje osobitné povolenie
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

            window.addEventListener("devicemotion", detectFlick);

            motionEnabled = true;

            document.getElementById("permissionButton").textContent =
                "Flick je zapnutý";

            document.getElementById("status").textContent =
                "Flickni mobilom a tón zaznie.";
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

            // Citlivosť flicku
            const threshold = 18;

            // Zabráni opakovanému prehrávaniu
            // pri jednom zatrasení
            const now = Date.now();

            if (strength > threshold && now - lastFlick > 700) {
                lastFlick = now;
                playTone(selectedFrequency);
            }
        }
    </script>

</body>
</html>

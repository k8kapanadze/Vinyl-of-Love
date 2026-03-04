<!DOCTYPE html>
<html lang="ka">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ჩემი ხმა შენთვის | HER Edition</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"/>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fira+Go:wght@300;400;700&family=Playfair+Display:ital@1&display=swap');

        :root {
            --her-orange: #ff4d31;
            --her-bg: #f4e9e2;
        }

        body {
            background-color: var(--her-bg);
            font-family: 'Fira Go', sans-serif;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            color: #333;
        }

        /* ვინილის ფირფიტის დიზაინი */
        .vinyl-container {
            position: relative;
            width: 280px;
            height: 280px;
            margin-bottom: 40px;
        }

        .vinyl {
            width: 100%;
            height: 100%;
            background: #111;
            border-radius: 50%;
            border: 10px solid #222;
            position: relative;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            display: flex;
            align-items: center;
            justify-content: center;
            transition: transform 1s ease-in-out;
        }

        .vinyl::after {
            content: '';
            position: absolute;
            inset: 5px;
            border: 1px solid rgba(255,255,255,0.1);
            border-radius: 50%;
        }

        .vinyl-center {
            width: 80px;
            height: 80px;
            background: var(--her-orange);
            border-radius: 50%;
            z-index: 10;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 5px solid #111;
        }

        .spinning {
            animation: rotateVinyl 4s linear infinite;
        }

        @keyframes rotateVinyl {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        /* სუბტიტრების სტილი */
        #lyrics {
            height: 60px;
            text-align: center;
            font-size: 1.25rem;
            font-style: italic;
            font-family: 'Playfair Display', serif;
            color: var(--her-orange);
            max-width: 80%;
            margin: 0 auto;
        }

        .btn-play {
            background: var(--her-orange);
            color: white;
            padding: 15px 40px;
            border-radius: 50px;
            font-weight: bold;
            letter-spacing: 2px;
            transition: all 0.3s;
            box-shadow: 0 5px 15px rgba(255, 77, 49, 0.4);
        }

        .btn-play:hover { transform: scale(1.05); }

        .photo-overlay {
            position: fixed;
            top: 20px;
            right: 20px;
            width: 120px;
            transform: rotate(5deg);
            border: 8px solid white;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            display: none;
        }
    </style>
</head>
<body>

    <div class="text-center w-full">
        <div class="flex justify-center">
            <div class="vinyl-container">
                <div class="vinyl" id="vinyl">
                    <div class="vinyl-center">
                        <span class="text-white text-xs font-bold tracking-tighter text-center">LISTEN TO<br>MY HEART</span>
                    </div>
                </div>
            </div>
        </div>

        <div id="lyrics" class="mb-10">დააჭირე მოსასმენად...</div>

        <button id="playBtn" onclick="startLetter()" class="btn-play">PLAY LETTER</button>

        <p class="mt-12 text-[10px] uppercase tracking-widest text-gray-400">პერსონალური წერილი • 8 მარტი, 2026</p>
    </div>

    <img src="https://images.unsplash.com/photo-1516589174184-c685266e430c?q=80&w=500" id="loverPhoto" class="photo-overlay animate__animated">

    <audio id="myAudio">
        <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
    </audio>

    <script>
        const audio = document.getElementById('myAudio');
        const vinyl = document.getElementById('vinyl');
        const lyrics = document.getElementById('lyrics');
        const playBtn = document.getElementById('playBtn');
        const photo = document.getElementById('loverPhoto');

        // სინქრონული ტექსტები (წამების მიხედვით)
        const timeline = [
            { time: 1, text: "პირველ რიგში, მინდოდა მეთქვა..." },
            { time: 4, text: "რომ შენი ხმა ჩემთვის ყველაზე ტკბილი მელოდიაა." },
            { time: 8, text: "ამიტომ გადავწყვიტე, ჩემი ხმით მოგლოცო ეს დღე." },
            { time: 12, text: "შენ ხარ ჩემი 'ის' (Her)..." },
            { time: 15, text: "გილოცავ 8 მარტს, საყვარელო! ✨" }
        ];

        function startLetter() {
            audio.play();
            vinyl.classList.add('spinning');
            playBtn.style.display = 'none';
            
            // ფოტოს გამოჩენა
            setTimeout(() => {
                photo.style.display = 'block';
                photo.classList.add('animate__fadeInRight');
            }, 3000);

            // ტექსტების სინქრონიზაცია
            audio.ontimeupdate = () => {
                const currentTime = Math.floor(audio.currentTime);
                const currentText = timeline.find(item => item.time === currentTime);
                
                if (currentText) {
                    lyrics.classList.remove('animate__fadeInUp');
                    void lyrics.offsetWidth; // Restart animation
                    lyrics.innerText = currentText.text;
                    lyrics.classList.add('animate__animated', 'animate__fadeInUp');
                }
            };

            // როცა დამთავრდება
            audio.onended = () => {
                vinyl.classList.remove('spinning');
                lyrics.innerText = "სამუდამოდ შენი.";
            };
        }
    </script>
</body>
</html>

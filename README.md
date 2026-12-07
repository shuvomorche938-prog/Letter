<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>To Ahona ♡ | Happy Letter Day</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Cormorant Garamond for elegant serif, Inter for UI, Great Vibes for signature -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400&family=Great+Vibes&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">
    
    <style>
        /* Custom font families */
        .font-serif-letter {
            font-family: 'Cormorant Garamond', Georgia, serif;
        }
        .font-signature {
            font-family: 'Great Vibes', cursive;
        }
        .font-ui {
            font-family: 'Inter', sans-serif;
        }

        /* Soft romantic background gradient */
        body {
            background: radial-gradient(circle at top left, #FDF8F5 0%, #F9EAE6 50%, #F4DCD6 100%);
            color: #3A2E2E;
            overflow-x: hidden;
            min-height: 100vh;
        }

        /* Floating Petals / Hearts Animation */
        .petal {
            position: fixed;
            top: -10vh;
            pointer-events: none;
            z-index: 0;
            animation: floatDown linear infinite;
            opacity: 0.55;
        }

        @keyframes floatDown {
            0% {
                transform: translateY(-10vh) translateX(0) rotate(0deg);
                opacity: 0;
            }
            15% {
                opacity: 0.6;
            }
            85% {
                opacity: 0.5;
            }
            100% {
                transform: translateY(110vh) translateX(30px) rotate(360deg);
                opacity: 0;
            }
        }

        /* Envelope 3D & Flap Animations */
        .envelope-wrapper {
            perspective: 1200px;
            transition: transform 0.6s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.5s ease;
        }

        .envelope-wrapper:hover {
            transform: translateY(-4px);
        }

        .envelope-flap {
            transform-origin: top center;
            transition: transform 0.7s cubic-bezier(0.4, 0, 0.2, 1);
            z-index: 30;
        }

        .envelope-open .envelope-flap {
            transform: rotateX(180deg);
            z-index: 10;
        }

        .wax-seal {
            transition: transform 0.4s ease, opacity 0.4s ease;
        }

        .envelope-open .wax-seal {
            transform: scale(1.2);
            opacity: 0;
            pointer-events: none;
        }

        /* Letter Card Reveal */
        .letter-card {
            opacity: 0;
            transform: translateY(30px) scale(0.97);
            transition: opacity 0.8s ease, transform 0.8s cubic-bezier(0.22, 1, 0.36, 1);
            pointer-events: none;
        }

        .letter-card.visible {
            opacity: 1;
            transform: translateY(0) scale(1);
            pointer-events: auto;
        }

        /* Subtle paper texture effect */
        .paper-surface {
            background-color: #FFFDFB;
            background-image: radial-gradient(#E8D5D0 0.5px, transparent 0.5px);
            background-size: 24px 24px;
            box-shadow: 0 20px 50px -12px rgba(138, 86, 86, 0.15), 0 0 0 1px rgba(201, 138, 139, 0.2);
        }

        /* Gentle pulse for tap prompt */
        @keyframes softPulse {
            0%, 100% { opacity: 0.65; transform: scale(1); }
            50% { opacity: 1; transform: scale(1.03); }
        }
        .animate-soft-pulse {
            animation: softPulse 2.4s ease-in-out infinite;
        }
    </style>
</head>
<body class="font-ui antialiased selection:bg-rose-200 selection:text-rose-900 flex flex-col items-center justify-center min-h-screen p-4 sm:p-6 md:p-10 relative">

    <!-- Floating Background Petals Container -->
    <div id="petals-container" aria-hidden="true"></div>

    <!-- Top Controls: Happy Letter Day Badge & Music Toggle -->
    <header class="w-full max-w-2xl flex items-center justify-between mb-6 z-20 relative">
        <div class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-full bg-white/70 backdrop-blur-sm border border-rose-200/70 shadow-sm text-xs sm:text-sm font-medium text-rose-800/80 tracking-wide">
            <span>Happy Letter Day</span>
            <span class="text-rose-500">♡</span>
        </div>

        <button id="music-toggle" type="button" aria-label="Toggle ambient music"
            class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/70 hover:bg-white/95 backdrop-blur-sm border border-rose-200/70 shadow-sm text-xs sm:text-sm font-medium text-rose-800/80 transition-all duration-200 active:scale-95 cursor-pointer">
            <span id="music-icon">🔇</span>
            <span id="music-label">Play Melody</span>
        </button>
    </header>

    <!-- Main Interactive Stage -->
    <main class="w-full max-w-2xl flex-1 flex flex-col items-center justify-center z-10 relative my-2">

        <!-- 1. SEALED ENVELOPE SCREEN -->
        <section id="envelope-section" class="w-full flex flex-col items-center justify-center transition-all duration-500">
            <div id="envelope" role="button" tabindex="0" aria-label="Tap to open letter for Ahona"
                class="envelope-wrapper relative w-full max-w-md aspect-[4/3] cursor-pointer select-none">
                
                <!-- Envelope Back / Base -->
                <div class="absolute inset-0 rounded-2xl bg-gradient-to-br from-[#F7E3DF] to-[#EED2CC] border border-rose-300/60 shadow-xl overflow-hidden flex flex-col items-center justify-center p-6 text-center">
                    <!-- Subtle inner border -->
                    <div class="w-full h-full border border-dashed border-rose-300/50 rounded-xl flex flex-col items-center justify-center">
                    </div>
                </div>

                <!-- Envelope Bottom & Side Flaps (Visual depth) -->
                <div class="absolute inset-0 rounded-2xl overflow-hidden pointer-events-none z-20">
                    <!-- Left flap -->
                    <div class="absolute top-0 left-0 w-1/2 h-full bg-gradient-to-r from-[#F3DAD5]/90 to-transparent" style="clip-path: polygon(0 0, 100% 50%, 0 100%);"></div>
                    <!-- Right flap -->
                    <div class="absolute top-0 right-0 w-1/2 h-full bg-gradient-to-l from-[#F3DAD5]/90 to-transparent" style="clip-path: polygon(100% 0, 0 50%, 100% 100%);"></div>
                    <!-- Bottom flap -->
                    <div class="absolute bottom-0 left-0 w-full h-3/5 bg-gradient-to-t from-[#EBC7C0] to-[#F5DFDA] border-t border-rose-300/40" style="clip-path: polygon(0 100%, 50% 15%, 100% 100%);"></div>
                </div>

                <!-- Envelope Top Flap -->
                <div class="envelope-flap absolute top-0 left-0 w-full h-3/5 rounded-t-2xl overflow-hidden pointer-events-none">
                    <div class="w-full h-full bg-gradient-to-b from-[#F9EAE6] to-[#EED0C9] border-b border-rose-300/50 shadow-sm"
                        style="clip-path: polygon(0 0, 100% 0, 50% 85%);">
                    </div>
                </div>

                <!-- Wax Seal -->
                <div class="wax-seal absolute top-[46%] left-1/2 -translate-x-1/2 -translate-y-1/2 z-40 flex items-center justify-center">
                    <div class="w-14 h-14 sm:w-16 sm:h-16 rounded-full bg-gradient-to-br from-[#C97A7E] to-[#9E4F54] shadow-lg border-2 border-rose-200/60 flex items-center justify-center text-white text-2xl sm:text-3xl">
                        ♡
                    </div>
                </div>

                <!-- Addressed Label on Envelope -->
                <div class="absolute bottom-6 left-0 right-0 z-30 text-center px-4 pointer-events-none">
                    <p class="font-serif-letter italic text-lg sm:text-xl text-rose-950/90 font-medium tracking-wide">
                        To my favourite person, Ahona ♡
                    </p>
                </div>
            </div>

            <!-- Tap to Open Prompt -->
            <p class="mt-7 text-sm sm:text-base text-rose-800/75 font-medium tracking-wide animate-soft-pulse">
                Tap the wax seal to open
            </p>
        </section>

        <!-- 2. OPENED LETTER CARD -->
        <article id="letter-section" class="letter-card hidden w-full">
            <div class="paper-surface rounded-2xl sm:rounded-3xl p-6 sm:p-10 md:p-12 relative overflow-hidden">
                
                <!-- Delicate top rose-gold divider -->
                <div class="flex items-center justify-center gap-3 mb-8">
                    <span class="h-px w-12 bg-rose-300/60"></span>
                    <span class="text-rose-400 text-sm">♡</span>
                    <span class="h-px w-12 bg-rose-300/60"></span>
                </div>

                <!-- Framed Photo of Ahona -->
                <div class="flex justify-center mb-8">
                    <div id="photo-frame" role="button" tabindex="0" aria-label="Tap to add Ahona's photo"
                        class="relative p-2.5 sm:p-3 bg-white rounded-2xl shadow-lg border border-rose-200/80 max-w-[240px] sm:max-w-[270px] w-full transform -rotate-1 hover:rotate-0 transition-transform duration-500 cursor-pointer group">
                        <!-- Delicate vintage corner accents -->
                        <span class="absolute top-1.5 left-1.5 w-3 h-3 border-t-2 border-l-2 border-rose-300/80 rounded-tl-sm pointer-events-none"></span>
                        <span class="absolute top-1.5 right-1.5 w-3 h-3 border-t-2 border-r-2 border-rose-300/80 rounded-tr-sm pointer-events-none"></span>
                        <span class="absolute bottom-1.5 left-1.5 w-3 h-3 border-b-2 border-l-2 border-rose-300/80 rounded-bl-sm pointer-events-none"></span>
                        <span class="absolute bottom-1.5 right-1.5 w-3 h-3 border-b-2 border-r-2 border-rose-300/80 rounded-br-sm pointer-events-none"></span>

                        <!-- Hidden file input for selecting photo -->
                        <input type="file" id="photo-input" accept="image/*" class="hidden">

                        <div class="overflow-hidden rounded-xl aspect-[3/4] bg-rose-50/80 relative flex items-center justify-center">
                            <!-- Aesthetic Placeholder (hidden by default when ahona.jpg loads) -->
                            <div id="photo-placeholder" class="hidden flex-col items-center justify-center p-4 text-center text-rose-800/70 group-hover:text-rose-900 transition-colors">
                                <span class="text-3xl mb-2">📷</span>
                                <span class="font-serif-letter text-base sm:text-lg font-medium leading-snug">
                                    Tap to add Ahona's photo ♡
                                </span>
                            </div>

                            <!-- Default Photo for GitHub Pages (ahona.jpg) -->
                            <img id="ahona-photo" src="ahona.jpg" alt="Ahona"
                                 onerror="this.classList.add('hidden'); document.getElementById('photo-placeholder').classList.remove('hidden'); document.getElementById('photo-placeholder').classList.add('flex');"
                                 class="w-full h-full object-cover object-center">
                        </div>
                        <p class="mt-2.5 text-center font-signature text-xl sm:text-2xl text-rose-800/85">
                            My favourite person ♡
                        </p>
                    </div>
                </div>

                <!-- Letter Content (Exact word-for-word text) -->
                <div class="font-serif-letter text-[#3A2E2E] text-lg sm:text-xl leading-relaxed sm:leading-loose space-y-5">
                    <p class="font-semibold text-xl sm:text-2xl text-rose-950">
                        To my favourite person, Ahona. ♡
                    </p>

                    <p>
                        I don’t really know where to begin, because sometimes words aren’t enough to express how much someone means to you.
                    </p>

                    <p>
                        But today, I just want to remind you how special you are to me.
                    </p>

                    <p>
                        You came into my life, and somehow, the little things started feeling more beautiful. Your smile, your voice, your silly talks, your random moods, and even the smallest moments with you mean more to me than you could ever imagine.
                    </p>

                    <p>
                        I don’t promise that I’ll always be perfect. I’ll make mistakes, sometimes I’ll misunderstand things, and sometimes I might not know how to express what I’m feeling. But one thing I never want you to doubt is how genuinely I love you.
                    </p>

                    <p>
                        I don’t just want to be someone who makes you smile on your good days. I want to be someone you can lean on when everything feels difficult. Someone who listens to you, understands you, supports your dreams and stays beside you through every phase of life.
                    </p>

                    <p>
                        If I could ask for one thing, it would be to experience all the little moments of life with you. Growing together, making memories, celebrating birthdays, having silly arguments, making up, and someday looking back at everything we’ve been through.
                    </p>

                    <p>
                        Thank you for being a part of my life. Thank you for being you.
                    </p>

                    <p>
                        And if I ever fail to put my feelings into words, remember this: Out of all the people in this world, you’re still the person my heart chooses. Every single time.
                    </p>

                    <p class="font-medium text-rose-950">
                        I love you, Ahona. More than these words could ever explain.
                    </p>

                    <div class="pt-4">
                        <p class="font-serif-letter text-lg sm:text-xl text-rose-900/90">Forever yours,</p>
                        <p class="font-signature text-3xl sm:text-4xl text-rose-800 mt-1">Shuvo. ♡</p>
                    </div>
                </div>

                <!-- Bottom Action: Close / Replay -->
                <div class="mt-10 pt-6 border-t border-rose-200/60 flex justify-center">
                    <button id="close-letter-btn" type="button"
                        class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-rose-50 hover:bg-rose-100 text-rose-800 border border-rose-200/80 text-sm font-medium transition-all duration-200 active:scale-95 cursor-pointer shadow-sm">
                        <span>Close Letter</span>
                        <span class="text-rose-400">↺</span>
                    </button>
                </div>
            </div>
        </article>

    </main>

    <!-- Subtle Footer -->
    <footer class="mt-6 text-center text-xs text-rose-800/50 z-10 relative">
        Made with ♡ for Ahona
    </footer>

    <script>
        // ==========================================
        // 1. Floating Petals / Hearts Background
        // ==========================================
        (function createPetals() {
            const container = document.getElementById('petals-container');
            const symbols = ['♡', '❀', '✿', '·'];
            const colors = ['#E5A9A9', '#D98A8C', '#F2C6C2', '#C98A8B'];
            const count = 18;

            for (let i = 0; i < count; i++) {
                const el = document.createElement('span');
                el.className = 'petal select-none';
                el.textContent = symbols[i % symbols.length];
                el.style.left = `${Math.random() * 100}vw`;
                el.style.fontSize = `${12 + Math.random() * 14}px`;
                el.style.color = colors[i % colors.length];
                el.style.animationDuration = `${10 + Math.random() * 12}s`;
                el.style.animationDelay = `${Math.random() * 10}s`;
                container.appendChild(el);
            }
        })();

        // ==========================================
        // 2. Envelope & Letter State Transitions
        // ==========================================
        const envelopeSection = document.getElementById('envelope-section');
        const envelope = document.getElementById('envelope');
        const letterSection = document.getElementById('letter-section');
        const closeLetterBtn = document.getElementById('close-letter-btn');

        let isOpen = false;

        function openLetter() {
            if (isOpen) return;
            isOpen = true;

            // Animate envelope flap opening
            envelope.classList.add('envelope-open');

            // After flap opens, fade out envelope and reveal letter card
            setTimeout(() => {
                envelopeSection.style.opacity = '0';
                envelopeSection.style.transform = 'scale(0.95)';
                
                setTimeout(() => {
                    envelopeSection.classList.add('hidden');
                    letterSection.classList.remove('hidden');
                    
                    // Trigger reflow before adding visible class for smooth transition
                    void letterSection.offsetWidth;
                    letterSection.classList.add('visible');
                    window.scrollTo({ top: 0, behavior: 'smooth' });
                }, 400);
            }, 650);
        }

        function closeLetter() {
            if (!isOpen) return;
            isOpen = false;

            // Fade out letter card
            letterSection.classList.remove('visible');

            setTimeout(() => {
                letterSection.classList.add('hidden');
                envelopeSection.classList.remove('hidden');
                
                // Reset envelope state
                envelope.classList.remove('envelope-open');
                void envelopeSection.offsetWidth;
                envelopeSection.style.opacity = '1';
                envelopeSection.style.transform = 'scale(1)';
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }, 500);
        }

        envelope.addEventListener('click', openLetter);
        envelope.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' || e.key === ' ') {
                e.preventDefault();
                openLetter();
            }
        });
        closeLetterBtn.addEventListener('click', closeLetter);

        // ==========================================
        // 3. Gentle Ambient Melody (Web Audio API)
        // ==========================================
        const musicToggle = document.getElementById('music-toggle');
        const musicIcon = document.getElementById('music-icon');
        const musicLabel = document.getElementById('music-label');

        let audioCtx = null;
        let isPlaying = false;
        let melodyInterval = null;
        let noteIndex = 0;

        // Soft, warm romantic chord progression (Fmaj7 - Dm7 - Bbmaj7 - C7sus4)
        const notes = [
            349.23, 440.00, 523.25, 659.25, // Fmaj7
            293.66, 349.23, 440.00, 523.25, // Dm7
            233.08, 293.66, 349.23, 440.00, // Bbmaj7
            261.63, 349.23, 392.00, 466.16  // C7sus4
        ];

        function playSoftNote(freq) {
            if (!audioCtx || !isPlaying) return;
            try {
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();

                osc.type = 'sine';
                osc.frequency.setValueAtTime(freq, audioCtx.currentTime);

                // Gentle bell-like envelope
                gain.gain.setValueAtTime(0.001, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.04, audioCtx.currentTime + 0.15);
                gain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + 2.2);

                osc.connect(gain);
                gain.connect(audioCtx.destination);

                osc.start();
                osc.stop(audioCtx.currentTime + 2.3);
            } catch (err) {
                // Ignore audio context errors gracefully
            }
        }

        function toggleMusic() {
            if (!isPlaying) {
                if (!audioCtx) {
                    const AudioContext = window.AudioContext || window.webkitAudioContext;
                    audioCtx = new AudioContext();
                }
                if (audioCtx.state === 'suspended') {
                    audioCtx.resume();
                }

                isPlaying = true;
                musicIcon.textContent = '🎵';
                musicLabel.textContent = 'Mute Melody';

                playSoftNote(notes[noteIndex % notes.length]);
                noteIndex++;

                melodyInterval = setInterval(() => {
                    playSoftNote(notes[noteIndex % notes.length]);
                    noteIndex++;
                }, 900);
            } else {
                isPlaying = false;
                musicIcon.textContent = '🔇';
                musicLabel.textContent = 'Play Melody';
                if (melodyInterval) {
                    clearInterval(melodyInterval);
                    melodyInterval = null;
                }
            }
        }

        musicToggle.addEventListener('click', toggleMusic);

        // ==========================================
        // 4. Interactive Polaroid Photo Upload & Storage
        // ==========================================
        const photoFrame = document.getElementById('photo-frame');
        const photoInput = document.getElementById('photo-input');
        const photoPlaceholder = document.getElementById('photo-placeholder');
        const ahonaPhoto = document.getElementById('ahona-photo');
        const PHOTO_STORAGE_KEY = 'ahona_letter_photo';

        function displayPhoto(dataUrl) {
            ahonaPhoto.src = dataUrl;
            ahonaPhoto.classList.remove('hidden');
            photoPlaceholder.classList.add('hidden');
            photoPlaceholder.classList.remove('flex');
        }

        // Load saved photo from localStorage on page load if user uploaded a custom one
        try {
            const savedPhoto = localStorage.getItem(PHOTO_STORAGE_KEY);
            if (savedPhoto) {
                displayPhoto(savedPhoto);
            }
        } catch (err) {
            // Ignore localStorage access errors
        }

        // Open file picker when clicking or pressing Enter/Space on the frame
        photoFrame.addEventListener('click', () => photoInput.click());
        photoFrame.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' || e.key === ' ') {
                e.preventDefault();
                photoInput.click();
            }
        });

        // Handle file selection
        photoInput.addEventListener('change', (e) => {
            const file = e.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(event) {
                const dataUrl = event.target.result;
                displayPhoto(dataUrl);
                try {
                    localStorage.setItem(PHOTO_STORAGE_KEY, dataUrl);
                } catch (err) {
                    // Ignore quota exceeded errors if image is very large
                }
            };
            reader.readAsDataURL(file);
        });
    </script>
</body>
</html>

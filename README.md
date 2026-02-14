<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Galaxia del Amor Infinito</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.158.0/build/three.min.js"></script>
    <style type="text/tailwindcss">
        @layer utilities {
            .text-shadow-glow {
                text-shadow: 0 0 10px #ffeb3b, 0 0 20px #ffeb3b, 0 0 30px #ffeb3b, 0 0 40px #ffc107;
            }
            .star {
                position: absolute;
                background-color: white;
                border-radius: 50%;
                animation: twinkle linear infinite;
            }
            .heart {
                position: absolute;
                background-color: #e91e63;
                clip-path: polygon(50% 0%, 61% 35%, 98% 35%, 68% 57%, 79% 91%, 50% 70%, 21% 91%, 32% 57%, 2% 35%, 39% 35%);
                animation: float ease-in-out infinite, pulse ease-in-out infinite;
            }
        }
        @keyframes twinkle {
            0%, 100% { opacity: 0.3; }
            50% { opacity: 1; }
        }
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .phrase-item {
            animation: fadeIn 0.5s ease forwards;
        }
    </style>
</head>
<body class="bg-black min-h-screen overflow-x-hidden">
    <!-- Contenedor 3D de la galaxia -->
    <div id="galaxy-container" class="fixed inset-0 z-0"></div>

    <!-- Mensaje central -->
    <div class="fixed inset-0 flex items-center justify-center z-10 pointer-events-none">
        <h1 class="text-[clamp(2rem,8vw,5rem)] font-bold text-yellow-400 text-shadow-glow text-center px-4">
            TE AMO INFINITAMENTE MI PRINCESITA CHIQUITITITA💛
        </h1>
    </div>

    <!-- Sección de frases de amor -->
    <div class="relative z-20 pt-[100vh] pb-20 px-4 md:px-8">
        <h2 class="text-3xl md:text-4xl font-bold text-pink-500 text-center mb-10">MIL FRASES DE AMOR PARA TI</h2>
        <div id="phrases-container" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 max-w-7xl mx-auto"></div>
    </div>

    <script>
        // --- CREACIÓN DE LA GALAXIA 3D ---
        const scene = new THREE.Scene();
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        document.getElementById('galaxy-container').appendChild(renderer.domElement);

        // Partículas de la galaxia
        const particlesGeometry = new THREE.BufferGeometry();
        const particlesCount = 5000;
        const posArray = new Float32Array(particlesCount * 3);
        const colorArray = new Float32Array(particlesCount * 3);

        for(let i = 0; i < particlesCount * 3; i++){
            posArray[i] = (Math.random() - 0.5) * 200;
            // Colores: amarillos, rosados y blancos
            if(i % 3 === 0){ // Rojo
                colorArray[i] = Math.random() * 0.8 + 0.2;
            } else if(i % 3 === 1){ // Verde
                colorArray[i] = Math.random() * 0.6 + 0.2;
            } else { // Azul
                colorArray[i] = Math.random() * 0.8 + 0.1;
            }
        }

        particlesGeometry.setAttribute('position', new THREE.BufferAttribute(posArray, 3));
        particlesGeometry.setAttribute('color', new THREE.BufferAttribute(colorArray, 3));

        const particlesMaterial = new THREE.PointsMaterial({
            size: 0.5,
            vertexColors: true,
            transparent: true,
            blending: THREE.AdditiveBlending
        });

        const particlesMesh = new THREE.Points(particlesGeometry, particlesMaterial);
        scene.add(particlesMesh);

        camera.position.z = 30;

        // Animación de la galaxia
        function animateGalaxy() {
            requestAnimationFrame(animateGalaxy);
            particlesMesh.rotation.x += 0.0005;
            particlesMesh.rotation.y += 0.0008;
            renderer.render(scene, camera);
        }
        animateGalaxy();

        // Ajustar tamaño al cambiar ventana
        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });

        // --- CREACIÓN DE ESTRELLAS Y CORAZONES EN EL FONDO ---
        function createStarsAndHearts() {
            const count = 200;
            const container = document.body;

            for(let i = 0; i < count; i++){
                // Alternar entre estrellas y corazones
                const element = document.createElement('div');
                if(i % 3 === 0){
                    element.classList.add('heart');
                    const size = Math.random() * 15 + 5;
                    element.style.width = `${size}px`;
                    element.style.height = `${size}px`;
                    element.style.left = `${Math.random() * 100}vw`;
                    element.style.top = `${Math.random() * 100}vh`;
                    element.style.animationDuration = `${Math.random() * 5 + 3}s, ${Math.random() * 3 + 2}s`;
                    element.style.animationDelay = `${Math.random() * 5}s`;
                } else {
                    element.classList.add('star');
                    const size = Math.random() * 3 + 1;
                    element.style.width = `${size}px`;
                    element.style.height = `${size}px`;
                    element.style.left = `${Math.random() * 100}vw`;
                    element.style.top = `${Math.random() * 100}vh`;
                    element.style.animationDuration = `${Math.random() * 4 + 2}s`;
                    element.style.animationDelay = `${Math.random() * 3}s`;
                }
                container.appendChild(element);
            }
        }
        createStarsAndHearts();

        // --- MIL FRASES DE AMOR ---
        const lovePhrases = [
            "Eres el sueño que nunca quiero despertar.",
            "Mi corazón late solo por ti.",
            "Tú eres mi razón de ser.",
            "Cada día a tu lado es un regalo.",
            "Te amo más que ayer y menos que mañana.",
            "Eres mi sol en días nublados.",
            "Mi vida sin ti no tendría sentido.",
            "Tus ojos son mi universo favorito.",
            "Contigo, el paraíso está en la tierra.",
            "Eres la melodía que alegra mi alma.",
            "Te quiero más que a cualquier cosa en el mundo.",
            "Eres mi refugio, mi paz, mi amor.",
            "Cada sonrisa tuya ilumina mi día.",
            "Tú eres mi media naranja perfecta.",
            "Amarte es lo mejor que me ha pasado.",
            "Eres mi todo, mi princesa.",
            "Mis brazos están hechos para abrazarte.",
            "Tu risa es la música más bonita.",
            "Eres el amor de mi vida.",
            "Contigo, cada momento es especial.",
            "Te amo más allá de las estrellas.",
            "Eres mi felicidad asegurada.",
            "Mi corazón es tuyo para siempre.",
            "Tú eres mi sueño hecho realidad.",
            "Cada beso tuyo es un tesoro.",
            "Eres la luz que guía mi camino.",
            "Amarte es mi destino.",
            "Tú eres mi fortaleza y mi debilidad.",
            "Mi vida es mejor desde que te conocí.",
            "Te quiero con todo mi ser."
        ];

        // Completar hasta 1000 frases combinando variaciones y nuevas
        while(lovePhrases.length < 1000) {
            const bases = ["Eres mi ", "Mi ", "Tú eres mi ", "Contigo, mi ", "Te amo porque eres mi ", "Para mí, tú eres mi "];
            const complements = ["amor eterno", "razón de sonreír", "mejor compañía", "pasión", "esperanza", "felicidad", "refugio seguro", "estrella guía", "paraíso", "inspiración", "vida misma", "alma gemela", "gran amor", "todo", "niño/a perfecto/a", "príncipe/princesa", "deseo más grande", "ilusión diaria", "motivación", "bendición"];
            const randomPhrase = bases[Math.floor(Math.random() * bases.length)] + complements[Math.floor(Math.random() * complements.length)] + ".";
            lovePhrases.push(randomPhrase);
        }

        // Mostrar frases con animación
        const phrasesContainer = document.getElementById('phrases-container');
        lovePhrases.forEach((phrase, index) => {
            const phraseElement = document.createElement('div');
            phraseElement.classList.add('phrase-item', 'bg-gradient-to-r', 'from-purple-900/70', 'to-pink-900/70', 'p-4', 'rounded-lg', 'text-white', 'text-lg', 'shadow-lg', 'backdrop-blur-sm', 'opacity-0');
            phraseElement.style.animationDelay = `${index * 0.005}s`;
            phraseElement.textContent = `${index + 1}. ${phrase}`;
            phrasesContainer.appendChild(phraseElement);
        });
    </script>
</body>
</html>

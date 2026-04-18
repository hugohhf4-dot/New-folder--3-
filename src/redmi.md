<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HAV | Audio Visual Profesional</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Syncopate:wght@400;700&family=Inter:wght@300;400;900&display=swap');

        :root {
            --dorado-principal: #D4AF37;
            --cian-vibrante: #00F2FF;
            --negro-puro: #000000;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--negro-puro);
            color: #ffffff;
            overflow-x: hidden;
        }

        h1, h2, .logo-font {
            font-family: 'Syncopate', sans-serif;
        }

        /* --- GRADIENTES PERSONALIZADOS --- */
        .text-gold-gradient {
            background: linear-gradient(135deg, #996515 0%, #D4AF37 50%, #E5C687 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .border-tech {
            border: 1px solid rgba(0, 242, 255, 0.3);
            box-shadow: 0 0 15px rgba(0, 242, 255, 0.1);
        }

        .bg-tech-gradient {
            background: linear-gradient(180deg, rgba(0, 242, 255, 0.05) 0%, rgba(0, 0, 0, 0) 100%);
        }

        .btn-gold {
            background: linear-gradient(45deg, #996515, #D4AF37);
            transition: all 0.3s ease;
        }

        .btn-gold:hover {
            box-shadow: 0 0 20px rgba(212, 175, 55, 0.5);
            transform: translateY(-2px);
        }

        /* --- ANIMACIÓN DE FONDO --- */
        .grid-bg {
            background-image: 
                linear-gradient(rgba(0, 242, 255, 0.05) 1px, transparent 1px),
                linear-gradient(90deg, rgba(0, 242, 255, 0.05) 1px, transparent 1px);
            background-size: 50px 50px;
            perspective: 500px;
        }

        .hero-overlay {
            background: radial-gradient(circle at center, transparent 0%, #000000 100%);
        }
    </style>
</head>
<body>

    <nav class="fixed w-full z-50 px-6 py-4">
        <div class="max-w-7xl mx-auto flex justify-between items-center bg-black/60 backdrop-blur-md border border-white/10 rounded-2xl px-8 py-4">
            <div class="flex items-center gap-2">
                <div class="text-2xl font-bold tracking-tighter">
                    <span class="text-[#808080]">H</span><span class="text-[#4D4D4D]">A</span><span class="text-white">V</span>
                </div>
                <div class="h-6 w-[2px] bg-[#00F2FF] mx-2"></div>
                <span class="text-[10px] tracking-[0.4em] uppercase text-gray-400 hidden sm:block">Audiovisual <br> Experiencia</span>
            </div>
            
            <div class="hidden md:flex gap-8 items-center text-[11px] font-bold tracking-widest">
                <a href="#" class="hover:text-[#00F2FF] transition-colors">ALQUILER</a>
                <a href="#" class="hover:text-[#D4AF37] transition-colors">PANTALLAS LED</a>
                <a href="#" class="hover:text-[#00F2FF] transition-colors">SONIDO PRO</a>
                <a href="#" class="btn-gold px-6 py-3 rounded-full text-black">COTIZAR AHORA</a>
            </div>
        </div>
    </nav>

    <section class="relative min-h-screen flex items-center justify-center overflow-hidden pt-20">
        <div class="absolute inset-0 grid-bg opacity-30"></div>
        <div class="absolute inset-0 hero-overlay"></div>
        
        <div class="relative z-10 text-center px-6">
            <div class="inline-block px-4 py-1 border border-[#00F2FF] text-[#00F2FF] text-[10px] tracking-[0.5em] uppercase mb-6 rounded-full animate-pulse">
                Tecnología de Vanguardia
            </div>
            
            <h1 class="text-5xl md:text-8xl font-black mb-4 leading-tight">
                <span class="text-white">EVOLUCIONA TU</span><br>
                <span class="text-gold-gradient">ESPECTÁCULO</span>
            </h1>
            
            <p class="max-w-2xl mx-auto text-gray-400 text-lg md:text-xl font-light mb-10">
                Alquiler de pantallas LED de alta resolución y sistemas de sonido line-array para eventos de nivel internacional.
            </p>

            <div class="flex flex-col md:flex-row gap-6 justify-center">
                <button class="btn-gold text-black font-black px-12 py-5 rounded-sm uppercase text-xs tracking-widest">
                    Ver Catálogo
                </button>
                <button class="border border-[#00F2FF] text-[#00F2FF] hover:bg-[#00F2FF]/10 font-bold px-12 py-5 rounded-sm uppercase text-xs tracking-widest transition-all">
                    Nuestra Flota
                </button>
            </div>
        </div>

        <div class="absolute bottom-10 left-10 hidden lg:block">
            <div class="w-32 h-[1px] bg-[#00F2FF]/30 mb-2"></div>
            <div class="w-16 h-[1px] bg-[#D4AF37]/50"></div>
        </div>
    </section>

    <section class="py-24 relative bg-[#050505]">
        <div class="max-w-7xl mx-auto px-6">
            <div class="grid md:grid-cols-3 gap-8">
                
                <div class="border-tech bg-tech-gradient p-8 rounded-xl group hover:border-[#D4AF37] transition-all">
                    <i class="fa-solid fa-tv text-4xl text-[#00F2FF] mb-6 group-hover:text-[#D4AF37]"></i>
                    <h3 class="text-xl font-bold mb-4 tracking-wider">PANTALLAS LED P2.9 / P3.9</h3>
                    <p class="text-gray-500 text-sm leading-relaxed">
                        Brillo extremo y definición impecable para interiores y exteriores. Configuración de cualquier tamaño.
                    </p>
                </div>

                <div class="border-tech bg-tech-gradient p-8 rounded-xl group hover:border-[#D4AF37] transition-all transform md:-translate-y-4">
                    <i class="fa-solid fa-volume-high text-4xl text-[#00F2FF] mb-6 group-hover:text-[#D4AF37]"></i>
                    <h3 class="text-xl font-bold mb-4 tracking-wider">SONIDO LINE ARRAY</h3>
                    <p class="text-gray-500 text-sm leading-relaxed">
                        Sistemas de audio profesionales para conciertos y eventos corporativos de gran escala.
                    </p>
                </div>

                <div class="border-tech bg-tech-gradient p-8 rounded-xl group hover:border-[#D4AF37] transition-all">
                    <i class="fa-solid fa-microchip text-4xl text-[#00F2FF] mb-6 group-hover:text-[#D4AF37]"></i>
                    <h3 class="text-xl font-bold mb-4 tracking-wider">ESTRUCTURAS Y TRUSS</h3>
                    <p class="text-gray-500 text-sm leading-relaxed">
                        Montaje seguro y estético con estructuras certificadas para garantizar la estabilidad de tu evento.
                    </p>
                </div>

            </div>
        </div>
    </section>

    <footer class="py-10 border-t border-white/5 text-center">
        <p class="text-[10px] tracking-[0.3em] text-gray-600 uppercase">
            &copy; 2024 HUARACHI AUDIO VISUAL | INNOVACIÓN DIGITAL
        </p>
    </footer>

</body>
</html>
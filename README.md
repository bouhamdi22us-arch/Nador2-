<!DOCTYPE html>
<html lang="es" class="scroll-smooth dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <title>Nador, Marruecos | La Joya Oculta del Mediterráneo</title>
    
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cabinet+Grotesk:wght@400;700;800;900&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS v4 -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Plus Jakarta Sans', 'sans-serif'],
                        display: ['Cabinet Grotesk', 'sans-serif'],
                    },
                    colors: {
                        nador: {
                            sand: '#E6C594',
                            clay: '#D36B48',
                            terracotta: '#A84323',
                            azure: '#1282A2',
                            deepocean: '#0A2540',
                            night: '#080F19',
                        }
                    }
                }
            }
        }
    </script>
    
    <!-- GSAP & ScrollTrigger -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    
    <style>
        .glass-panel {
            background: rgba(10, 37, 64, 0.45);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(230, 197, 148, 0.15);
        }
        .text-gradient-gold {
            background: linear-gradient(135deg, #FFF0D4 0%, #E6C594 50%, #D36B48 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .text-gradient-azure {
            background: linear-gradient(135deg, #7CD2E6 0%, #1282A2 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .custom-scrollbar::-webkit-scrollbar {
            width: 6px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #080F19;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #D36B48;
            border-radius: 3px;
        }
    </style>
</head>
<body class="bg-nador-night text-slate-100 font-sans selection:bg-nador-clay selection:text-white overflow-x-hidden custom-scrollbar">

    <!-- FLOATING NAVIGATION -->
    <header class="fixed top-4 left-0 right-0 z-50 px-4 md:px-8 max-w-7xl mx-auto">
        <nav class="glass-panel rounded-full px-6 py-3.5 flex items-center justify-between shadow-2xl transition-all duration-300">
            <a href="#" class="flex items-center gap-2 group">
                <span class="w-8 h-8 rounded-full bg-nador-clay flex items-center justify-center text-white font-display font-black text-lg transition-transform group-hover:scale-105">N</span>
                <span class="font-display font-black text-xl tracking-wider text-gradient-gold">NADOR</span>
            </a>
            
            <div class="hidden md:flex items-center gap-8 font-medium text-sm text-slate-300">
                <a href="#experiencia" class="hover:text-nador-sand transition-colors">Experiencia</a>
                <a href="#destinos" class="hover:text-nador-sand transition-colors">Ruta Destacada</a>
                <a href="#gastronomia" class="hover:text-nador-sand transition-colors">Gastronomía</a>
                <a href="#laguna" class="hover:text-nador-sand transition-colors">Mar Chica</a>
            </div>

            <a href="#reservar" class="inline-flex items-center gap-2 bg-gradient-to-r from-nador-terracotta to-nador-clay text-white px-5 py-2.5 rounded-full font-semibold text-xs uppercase tracking-wider hover:opacity-90 transition-all shadow-lg shadow-nador-terracotta/20 active:scale-95">
                <span>Planear Tour</span>
                <i data-lucide="compass" class="w-4 h-4"></i>
            </a>
        </nav>
    </header>

    <!-- HERO SECTION -->
    <section class="relative min-h-[100dvh] flex items-center justify-center pt-24 pb-12 px-4 overflow-hidden">
        <!-- Background Imagery with Atmosphere Layer -->
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1539037116277-4db20889f2d4?auto=format&fit=crop&w=2000&q=85" alt="Nador Marruecos Panorama" class="w-full h-full object-cover object-center filter brightness-[0.4] contrast-[1.1] scale-105 transform hero-bg">
            <div class="absolute inset-0 bg-gradient-to-t from-nador-night via-nador-night/40 to-transparent"></div>
            <div class="absolute inset-0 bg-[radial-gradient(ellipse_at_center,_var(--tw-gradient-stops))] from-transparent via-nador-night/60 to-nador-night"></div>
        </div>

        <div class="relative z-10 max-w-5xl mx-auto text-center px-4">
            <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full glass-panel text-nador-sand text-xs md:text-sm font-semibold tracking-wide uppercase mb-6 hero-anim">
                <i data-lucide="map-pin" class="w-4 h-4 text-nador-clay"></i>
                <span>Norte de Marruecos • La Costa del Rif</span>
            </div>

            <h1 class="font-display font-black text-5xl md:text-7xl lg:text-8xl tracking-tight leading-[0.95] mb-8 hero-anim">
                DONDE EL <span class="text-gradient-gold">RIF</span> ABRAZA AL <span class="text-gradient-azure">MEDITERRÁNEO</span>
            </h1>

            <p class="text-lg md:text-xl text-slate-300 max-w-2xl mx-auto font-light leading-relaxed mb-10 hero-anim">
                Descubre Nador. Una fusión cautivadora de lagunas cristalinas, arquitectura refinada, volcanes dormidos y la auténtica hospitalidad amazigh.
            </p>

            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 hero-anim">
                <a href="#destinos" class="w-full sm:w-auto px-8 py-4 rounded-full bg-nador-sand text-nador-deepocean font-bold text-sm tracking-wider uppercase hover:bg-white transition-all shadow-xl shadow-nador-sand/10 flex items-center justify-center gap-2 group cursor-pointer">
                    <span>Explorar la Ruta</span>
                    <i data-lucide="arrow-right" class="w-4 h-4 transition-transform group-hover:translate-x-1"></i>
                </a>
                <a href="#virtual-tour" class="w-full sm:w-auto px-8 py-4 rounded-full glass-panel text-white font-medium text-sm tracking-wider uppercase hover:bg-white/10 transition-all flex items-center justify-center gap-2 cursor-pointer">
                    <i data-lucide="play-circle" class="w-4 h-4 text-nador-clay"></i>
                    <span>Ver Interactivo</span>
                </a>
            </div>

            <!-- Quick Stats Strip -->
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4 mt-16 pt-8 border-t border-white/10 max-w-4xl mx-auto hero-anim">
                <div class="text-center md:text-left">
                    <span class="block font-display font-bold text-3xl text-nador-sand">115 km²</span>
                    <span class="text-xs text-slate-400 font-medium uppercase tracking-wider">Laguna Mar Chica</span>
                </div>
                <div class="text-center md:text-left">
                    <span class="block font-display font-bold text-3xl text-gradient-azure">25°C</span>
                    <span class="text-xs text-slate-400 font-medium uppercase tracking-wider">Clima Promedio</span>
                </div>
                <div class="text-center md:text-left">
                    <span class="block font-display font-bold text-3xl text-nador-clay">Gourougou</span>
                    <span class="text-xs text-slate-400 font-medium uppercase tracking-wider">Monte Volcánico</span>
                </div>
                <div class="text-center md:text-left">
                    <span class="block font-display font-bold text-3xl text-slate-100">Amazigh</span>
                    <span class="text-xs text-slate-400 font-medium uppercase tracking-wider">Cultura & Alma</span>
                </div>
            </div>
        </div>
    </section>

    <!-- INTERACTIVE EXPEDITION / MAP PREVIEW -->
    <section id="experiencia" class="py-24 px-4 relative z-10 bg-gradient-to-b from-nador-night via-nador-deepocean/30 to-nador-night">
        <div class="max-w-7xl mx-auto">
            <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
                <div>
                    <span class="text-nador-clay font-mono text-xs uppercase tracking-widest block mb-2">// Puntos Insignia</span>
                    <h2 class="font-display font-extrabold text-4xl md:text-5xl text-slate-100">
                        La Esencia de Nador en 4 Actos
                    </h2>
                </div>
                <p class="text-slate-400 text-sm md:text-base max-w-md font-light">
                    Selecciona un enclave para desplegar su historia, secretos locales y las mejores horas para fotografiarlo.
                </p>
            </div>

            <!-- Interactive Tab System -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                <!-- Selectors -->
                <div class="lg:col-span-5 flex flex-col gap-3">
                    <button onclick="switchTab(0)" id="tab-btn-0" class="tab-btn active text-left p-6 rounded-2xl glass-panel transition-all duration-300 border-l-4 border-nador-clay bg-white/5">
                        <div class="flex items-center justify-between mb-2">
                            <span class="font-display font-bold text-xl text-nador-sand">01. Laguna Mar Chica</span>
                            <i data-lucide="waves" class="w-5 h-5 text-nador-azure"></i>
                        </div>
                        <p class="text-xs text-slate-300 line-clamp-2">Una albufera costera protegida de aguas calmas, ideal para aves migratorias y deportes náuticos.</p>
                    </button>

                    <button onclick="switchTab(1)" id="tab-btn-1" class="tab-btn text-left p-6 rounded-2xl glass-panel transition-all duration-300 border-l-4 border-transparent hover:border-nador-sand/50">
                        <div class="flex items-center justify-between mb-2">
                            <span class="font-display font-bold text-xl text-slate-200">02. Monte Gourougou</span>
                            <i data-lucide="mountain" class="w-5 h-5 text-nador-clay"></i>
                        </div>
                        <p class="text-xs text-slate-400 line-clamp-2">Antiguo volcán cubierto de bosques de eucalipto con vistas panorámicas sobre todo el litoral.</p>
                    </button>

                    <button onclick="switchTab(2)" id="tab-btn-2" class="tab-btn text-left p-6 rounded-2xl glass-panel transition-all duration-300 border-l-4 border-transparent hover:border-nador-sand/50">
                        <div class="flex items-center justify-between mb-2">
                            <span class="font-display font-bold text-xl text-slate-200">03. Cabo de Agua (Ras Kebdana)</span>
                            <i data-lucide="anchor" class="w-5 h-5 text-nador-sand"></i>
                        </div>
                        <p class="text-xs text-slate-400 line-clamp-2">Famoso por sus acantilados rojizos, playas vírgenes y la degustación del marisco más fresco de la región.</p>
                    </button>

                    <button onclick="switchTab(3)" id="tab-btn-3" class="tab-btn text-left p-6 rounded-2xl glass-panel transition-all duration-300 border-l-4 border-transparent hover:border-nador-sand/50">
                        <div class="flex items-center justify-between mb-2">
                            <span class="font-display font-bold text-xl text-slate-200">04. Zoco Oulad Mimoun</span>
                            <i data-lucide="shopping-bag" class="w-5 h-5 text-nador-terracotta"></i>
                        </div>
                        <p class="text-xs text-slate-400 line-clamp-2">El latido comercial de la ciudad: especias, tejidos rifeños, joyería de plata y artesanía viva.</p>
                    </button>
                </div>

                <!-- Display Panel -->
                <div class="lg:col-span-7">
                    <div class="relative rounded-3xl overflow-hidden glass-panel border border-white/10 min-h-[480px] flex flex-col justify-end p-8 group">
                        <img id="tab-img" src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=1200&q=85" alt="Mar Chica" class="absolute inset-0 w-full h-full object-cover transition-all duration-700 filter brightness-75 group-hover:scale-105">
                        <div class="absolute inset-0 bg-gradient-to-t from-nador-night via-nador-night/40 to-transparent"></div>

                        <div class="relative z-10">
                            <span id="tab-tag" class="px-3 py-1 rounded-full bg-nador-azure/80 text-white font-mono text-xs uppercase tracking-wider mb-3 inline-block">Santuario Natural</span>
                            <h3 id="tab-title" class="font-display font-black text-3xl md:text-4xl text-white mb-3">Laguna Mar Chica (Sebkha Bou Areg)</h3>
                            <p id="tab-desc" class="text-slate-300 text-sm md:text-base font-light mb-6 leading-relaxed"> Un ecosistema único separado del Mediterráneo por una estrecha barra de arena de 25 km. Lugar ideal para navegar al atardecer y avistar flamencos rosados.</p>

                            <div class="flex flex-wrap gap-4 pt-4 border-t border-white/15 text-xs text-slate-300">
                                <div class="flex items-center gap-1.5">
                                    <i data-lucide="clock" class="w-4 h-4 text-nador-sand"></i>
                                    <span id="tab-detail-1">Hora Ideal: 18:30 (Atardecer)</span>
                                </div>
                                <div class="flex items-center gap-1.5">
                                    <i data-lucide="compass" class="w-4 h-4 text-nador-clay"></i>
                                    <span id="tab-detail-2">Ubicación: A 5 min del centro</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- FEATURED IMMERSIVE SHOWCASE (BENTO GRID) -->
    <section id="destinos" class="py-24 px-4 relative z-10">
        <div class="max-w-7xl mx-auto">
            <div class="text-center max-w-2xl mx-auto mb-16">
                <span class="text-nador-sand font-mono text-xs uppercase tracking-widest mb-2 block">// Arquitectura & Naturaleza</span>
                <h2 class="font-display font-black text-4xl md:text-5xl text-slate-100 mb-4">Experiencias Visuales Únicas</h2>
                <p class="text-slate-400 font-light text-sm md:text-base">Nador no es solo un destino, es un contraste permanente entre tierras volcánicas y brisa marina.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 lg:grid-cols-4 gap-6">
                <!-- Bento 1: Large Feature -->
                <div class="md:col-span-2 lg:col-span-2 rounded-3xl overflow-hidden glass-panel relative group min-h-[380px] flex flex-col justify-end p-8 border border-white/10">
                    <img src="https://images.unsplash.com/photo-1544551763-46a013bb70d5?auto=format&fit=crop&w=1000&q=80" alt="Buceo y Aguas Cristalinas" class="absolute inset-0 w-full h-full object-cover filter brightness-70 group-hover:scale-105 transition-transform duration-500">
                    <div class="absolute inset-0 bg-gradient-to-t from-nador-night via-nador-night/20 to-transparent"></div>
                    <div class="relative z-10">
                        <span class="text-nador-sand font-mono text-xs uppercase tracking-wider block mb-1">Aventura Náutica</span>
                        <h3 class="font-display font-bold text-2xl md:text-3xl text-white mb-2">Aguas Turquesas de Tibouda</h3>
                        <p class="text-slate-300 text-xs md:text-sm font-light">Un pequeño pueblo de pescadores esculpido en acantilados salvajes. Nadar en sus calas es sumergirse en el Mediterráneo más virgen.</p>
                    </div>
                </div>

                <!-- Bento 2: Culture -->
                <div class="rounded-3xl overflow-hidden glass-panel p-6 flex flex-col justify-between border border-white/10 bg-gradient-to-br from-nador-deepocean to-nador-night">
                    <div class="w-12 h-12 rounded-2xl bg-nador-clay/20 text-nador-clay flex items-center justify-center mb-6">
                        <i data-lucide="sparkles" class="w-6 h-6"></i>
                    </div>
                    <div>
                        <span class="text-xs text-nador-sand font-mono uppercase">Legado Rifeño</span>
                        <h3 class="font-display font-bold text-xl text-white mt-1 mb-2">Identidad Amazigh</h3>
                        <p class="text-slate-400 text-xs font-light leading-relaxed">Siente el orgullo cultural a través de la música tradicional, la arquitectura vernácula y el arte del tejido a mano.</p>
                    </div>
                </div>

                <!-- Bento 3: Quote/Stat -->
                <div class="rounded-3xl overflow-hidden glass-panel p-6 flex flex-col justify-between border border-white/10 bg-nador-clay/10">
                    <i data-lucide="quote" class="w-8 h-8 text-nador-sand opacity-60"></i>
                    <p class="font-display font-bold text-lg text-slate-200 my-4 italic">"Nador posee la luz más serena de toda la costa norteafricana al caer la tarde."</p>
                    <span class="text-xs font-mono text-nador-clay uppercase tracking-wider">— Guía de Viajes Mediterráneo</span>
                </div>

                <!-- Bento 4: Gastronomy Teaser -->
                <div class="md:col-span-3 lg:col-span-4 rounded-3xl overflow-hidden glass-panel relative group min-h-[260px] flex flex-col md:flex-row items-center justify-between p-8 border border-white/10">
                    <div class="max-w-xl z-10 mb-6 md:mb-0">
                        <span class="text-nador-clay font-mono text-xs uppercase tracking-wider block mb-2">Sabores del Mar</span>
                        <h3 class="font-display font-bold text-3xl text-white mb-3">Sardinas Asadas & Tagine de Pescado</h3>
                        <p class="text-slate-300 text-sm font-light">En el puerto de Nador y Cabo de Agua, la pesca del día va directamente de la barca a las brasas sazonada con cherchoula casera.</p>
                    </div>
                    <a href="#gastronomia" class="z-10 px-6 py-3 rounded-full bg-nador-clay text-white font-semibold text-xs uppercase tracking-wider hover:bg-nador-terracotta transition-colors flex items-center gap-2 whitespace-nowrap">
                        <span>Ver Gastronomía</span>
                        <i data-lucide="utensils" class="w-4 h-4"></i>
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- GASTRONOMY SECTION -->
    <section id="gastronomia" class="py-24 px-4 relative z-10 bg-nador-deepocean/20">
        <div class="max-w-7xl mx-auto">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                <div class="lg:col-span-5">
                    <span class="text-nador-clay font-mono text-xs uppercase tracking-widest mb-2 block">// Arte Culinario</span>
                    <h2 class="font-display font-black text-4xl md:text-5xl text-slate-100 mb-6">Sabores que Cuentan Historias</h2>
                    <p class="text-slate-300 text-sm md:text-base font-light leading-relaxed mb-8">
                        La cocina de Nador es un cruce único entre la tradición gastronómica bereber y los regalos del mar Mediterráneo. Especias frescas, aceite de oliva local y mariscos capturados al alba.
                    </p>

                    <div class="space-y-4">
                        <div class="flex items-start gap-4 p-4 rounded-2xl glass-panel">
                            <div class="w-10 h-10 rounded-xl bg-nador-terracotta/20 text-nador-terracotta flex items-center justify-center shrink-0 mt-1">
                                <i data-lucide="fish" class="w-5 h-5"></i>
                            </div>
                            <div>
                                <h4 class="font-display font-bold text-slate-100 text-base">Fritura de Pescado Rifeña</h4>
                                <p class="text-xs text-slate-400 font-light mt-1">Sardinas, salmonetes y calamares fritos al punto con harina de sémola fina y limón fresco.</p>
                            </div>
                        </div>

                        <div class="flex items-start gap-4 p-4 rounded-2xl glass-panel">
                            <div class="w-10 h-10 rounded-xl bg-nador-sand/20 text-nador-sand flex items-center justify-center shrink-0 mt-1">
                                <i data-lucide="coffee" class="w-5 h-5"></i>
                            </div>
                            <div>
                                <h4 class="font-display font-bold text-slate-100 text-base">Té de Menta con Hierba Luisa</h4>
                                <p class="text-xs text-slate-400 font-light mt-1">El ritual del té al atardecer frente al paseo marítimo de la Marchica.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="lg:col-span-7 grid grid-cols-2 gap-4">
                    <div class="space-y-4">
                        <img src="https://images.unsplash.com/photo-1541518763669-27fef04b14e8?auto=format&fit=crop&w=600&q=80" alt="Plato Marroquí Tradicional" class="rounded-3xl w-full h-64 object-cover glass-panel border border-white/10">
                        <img src="https://images.unsplash.com/photo-1511690656952-34342bb7c2f2?auto=format&fit=crop&w=600&q=80" alt="Especias Zoco" class="rounded-3xl w-full h-48 object-cover glass-panel border border-white/10">
                    </div>
                    <div class="space-y-4 pt-8">
                        <img src="https://images.unsplash.com/photo-1590846406792-0adc7f938f1d?auto=format&fit=crop&w=600&q=80" alt="Té Marroquí" class="rounded-3xl w-full h-48 object-cover glass-panel border border-white/10">
                        <img src="https://images.unsplash.com/photo-1534422298391-e4f8c172dddb?auto=format&fit=crop&w=600&q=80" alt="Marisco Fresco" class="rounded-3xl w-full h-64 object-cover glass-panel border border-white/10">
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CALL TO ACTION / RESERVATION -->
    <section id="reservar" class="py-24 px-4 relative z-10">
        <div class="max-w-5xl mx-auto rounded-3xl glass-panel p-8 md:p-16 border border-nador-sand/20 relative overflow-hidden text-center">
            <div class="absolute -top-24 -right-24 w-96 h-96 bg-nador-clay/20 rounded-full blur-3xl pointer-events-none"></div>
            <div class="absolute -bottom-24 -left-24 w-96 h-96 bg-nador-azure/20 rounded-full blur-3xl pointer-events-none"></div>

            <div class="relative z-10 max-w-2xl mx-auto">
                <span class="text-nador-sand font-mono text-xs uppercase tracking-widest block mb-3">// Comienza tu Viaje</span>
                <h2 class="font-display font-black text-4xl md:text-5xl text-white mb-6">¿Listo para Descubrir el Secreto de Nador?</h2>
                <p class="text-slate-300 font-light text-sm md:text-base mb-8 leading-relaxed">
                    Diseñamos guías personalizadas y tours privados adaptados a tus fechas, intereses y ritmo de viaje.
                </p>

                <form onsubmit="event.preventDefault(); alert('¡Gracias! Te contactaremos pronto para coordinar tu viaje a Nador.');" class="flex flex-col sm:flex-row gap-3 max-w-md mx-auto">
                    <input type="email" placeholder="Tu correo electrónico" required class="bg-nador-night/80 border border-white/15 rounded-full px-6 py-3.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-nador-sand flex-1">
                    <button type="submit" class="bg-gradient-to-r from-nador-terracotta to-nador-clay text-white px-8 py-3.5 rounded-full font-bold text-xs uppercase tracking-wider hover:opacity-90 transition-all shadow-lg shadow-nador-terracotta/20 whitespace-nowrap">
                        Solicitar Info
                    </button>
                </form>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer class="py-12 px-4 border-t border-white/10 text-xs text-slate-500">
        <div class="max-w-7xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6">
            <div class="flex items-center gap-2">
                <span class="w-6 h-6 rounded-full bg-nador-clay flex items-center justify-center text-white font-display font-bold text-xs">N</span>
                <span class="font-display font-bold text-sm text-slate-300 tracking-wider">NADOR EXPEDITIONS</span>
            </div>

            <p class="text-center md:text-left">© 2026 Descubre Nador. Diseñado con pasión cultural por el Norte de Marruecos.</p>

            <div class="flex items-center gap-6 text-slate-400">
                <a href="#" class="hover:text-nador-sand transition-colors">Privacidad</a>
                <a href="#" class="hover:text-nador-sand transition-colors">Contacto</a>
                <a href="#" class="hover:text-nador-sand transition-colors">Instagram</a>
            </div>
        </div>
    </footer>

    <!-- INTERACTIVE LOGIC & ANIMATIONS -->
    <script>
        // Initialize Lucide Icons
        lucide.createIcons();

        // Content Data for Interactive Map/Tabs
        const tabData = [
            {
                title: "Laguna Mar Chica (Sebkha Bou Areg)",
                tag: "Santuario Natural",
                desc: "Un ecosistema único separado del Mediterráneo por una estrecha barra de arena de 25 km. Lugar ideal para navegar al atardecer y avistar flamencos rosados.",
                img: "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=1200&q=85",
                detail1: "Hora Ideal: 18:30 (Atardecer)",
                detail2: "Ubicación: A 5 min del centro"
            },
            {
                title: "Monte Gourougou",
                tag: "Naturaleza & Senderismo",
                desc: "Antiguo volcán de 900 metros de altitud. Sus laderas arboladas alborotan de vida silvestre, macacos de Berbería y miradores increíbles sobre la costa.",
                img: "https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=1200&q=85",
                detail1: "Hora Ideal: 09:00 (Mañana)",
                detail2: "Ubicación: 20 min en vehículo"
            },
            {
                title: "Cabo de Agua (Ras Kebdana)",
                tag: "Gastronomía & Costa",
                desc: "Pueblo costero pintoresco donde los acantilados rojizos chocan con playas de arena dorada. Punto de encuentro culinario para comer pescado fresco.",
                img: "https://images.unsplash.com/photo-1512100356356-de1b84283e18?auto=format&fit=crop&w=1200&q=85",
                detail1: "Hora Ideal: 14:00 (Almuerzo)",
                detail2: "Ubicación: 45 km al Este"
            },
            {
                title: "Zoco Oulad Mimoun",
                tag: "Cultura Viva",
                desc: "Sumérgete en un laberinto de colores, aromas a comino y menta fresca. El lugar ideal para adquirir aceites puros de argán, artesanía y joyas tradicionales.",
                img: "https://images.unsplash.com/photo-1532375810709-75b1da00537c?auto=format&fit=crop&w=1200&q=85",
                detail1: "Hora Ideal: 11:00 (Mercado)",
                detail2: "Ubicación: Centro Urbano"
            }
        ];

        function switchTab(index) {
            // Update Buttons Styling
            document.querySelectorAll('.tab-btn').forEach((btn, idx) => {
                if (idx === index) {
                    btn.classList.add('border-nador-clay', 'bg-white/5');
                    btn.classList.remove('border-transparent');
                } else {
                    btn.classList.remove('border-nador-clay', 'bg-white/5');
                    btn.classList.add('border-transparent');
                }
            });

            // Update Panel with Fade Effect
            const img = document.getElementById('tab-img');
            const title = document.getElementById('tab-title');
            const desc = document.getElementById('tab-desc');
            const tag = document.getElementById('tab-tag');
            const d1 = document.getElementById('tab-detail-1');
            const d2 = document.getElementById('tab-detail-2');

            gsap.to([img, title, desc, tag], {
                opacity: 0.3,
                duration: 0.2,
                onComplete: () => {
                    const data = tabData[index];
                    img.src = data.img;
                    title.textContent = data.title;
                    desc.textContent = data.desc;
                    tag.textContent = data.tag;
                    d1.textContent = data.detail1;
                    d2.textContent = data.detail2;

                    gsap.to([img, title, desc, tag], {
                        opacity: 1,
                        duration: 0.4
                    });
                }
            });
        }

        // GSAP Animations
        window.addEventListener('DOMContentLoaded', () => {
            gsap.registerPlugin(ScrollTrigger);

            // Hero Stagger Reveal
            gsap.from('.hero-anim', {
                y: 40,
                opacity: 0,
                duration: 1,
                stagger: 0.15,
                ease: 'power3.out'
            });

            // Gentle Hero Parallax
            gsap.to('.hero-bg', {
                scrollTrigger: {
                    trigger: 'body',
                    start: 'top top',
                    end: 'bottom top',
                    scrub: true
                },
                y: 100,
                scale: 1.1
            });
        });
    </script>
</body>
</html>

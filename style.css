<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Singularidad Órbita: Edición G</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Fuentes: Playfair Display, Plus Jakarta Sans y Roboto Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;0,800;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700&family=Roboto+Mono:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        serif: ['Playfair Display', 'serif'],
                        sans: ['Plus Jakarta Sans', 'sans-serif'],
                        mono: ['Roboto Mono', 'monospace'],
                    },
                    colors: {
                        forest: '#0a2e23',
                        pine: '#124032',
                        sage: '#e8efe9',
                        ivory: '#fafbf7',
                        copper: '#c87d55',
                        goldsoft: '#d9b372'
                    }
                }
            }
        }
    </script>

    <style>
        /* Estética Orgánica de Lujo Editorial (verde bosque profundo, marfil, salvia y cobre) */
        body {
            background-color: #fafbf7;
            color: #0a2e23;
        }

        .botanic-card {
            background: #ffffff;
            border: 1px solid rgba(10, 46, 35, 0.12);
            box-shadow: 0 14px 35px -20px rgba(10, 46, 35, 0.18);
        }

        .divider-copper {
            height: 2px;
            background: linear-gradient(90deg, transparent, #c87d55, transparent);
        }

        /* Optimización para guardar / imprimir en .PDF */
        @media print {
            body {
                background: #ffffff !important;
                color: #0a2e23 !important;
            }
            .no-print {
                display: none !important;
            }
            .botanic-card {
                box-shadow: none !important;
                border: 1px solid #cbd5e1 !important;
                break-inside: avoid;
            }
            .print-header-g {
                display: block !important;
            }
        }
    </style>
</head>
<body class="antialiased selection:bg-forest selection:text-ivory">

    <!-- Notificación flotante (sin alert) -->
    <div id="toast-g" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 transition-all duration-300 opacity-0 translate-y-6 pointer-events-none no-print">
        <div class="bg-forest text-ivory border border-goldsoft/50 px-5 py-3 rounded-full shadow-2xl flex items-center gap-3 text-sm font-medium">
            <i class="fa-solid fa-leaf text-goldsoft"></i>
            <span id="toast-g-msg">Listo</span>
        </div>
    </div>

    <!-- Navegación Superior -->
    <header class="sticky top-0 z-40 bg-ivory/90 backdrop-blur-md border-b border-forest/10 no-print">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <a href="#" class="flex items-center gap-3">
                <span class="w-9 h-9 rounded-full bg-forest text-goldsoft flex items-center justify-center text-sm">
                    <i class="fa-solid fa-seedling"></i>
                </span>
                <div class="leading-none">
                    <span class="font-serif font-bold text-lg text-forest block tracking-tight">Órbita <span class="italic text-copper">Singular</span></span>
                    <span class="font-mono text-[10px] text-forest/60 uppercase tracking-widest">Edición G • Investigación</span>
                </div>
            </a>

            <nav class="hidden md:flex items-center gap-6 text-xs font-mono uppercase tracking-wider text-forest/75">
                <a href="#planteamiento" class="hover:text-copper transition">Planteamiento</a>
                <a href="#matriz-impacto" class="hover:text-copper transition">Impacto</a>
                <a href="#musk-g" class="hover:text-copper transition">Elon Musk</a>
                <a href="#guion-g" class="hover:text-copper transition">Guion (2m)</a>
                <a href="#fuentes-g" class="hover:text-copper transition">Fuentes</a>
            </nav>

            <button onclick="exportarPDF_G()" class="bg-forest hover:bg-pine text-ivory font-semibold px-4 py-2 rounded-full text-xs sm:text-sm transition flex items-center gap-2 cursor-pointer shadow-md">
                <i class="fa-solid fa-file-pdf text-goldsoft"></i>
                <span>Guardar PDF</span>
            </button>
        </div>
    </header>

    <!-- Encabezado exclusivo para PDF -->
    <div class="hidden print-header-g max-w-4xl mx-auto pt-8 pb-4 border-b-2 border-forest mb-6 px-4">
        <p class="font-mono text-xs uppercase text-slate-600">Informe Académico • Edición G</p>
        <h1 class="font-serif text-3xl font-bold mt-1 text-forest">La Superinteligencia en la Era de la Singularidad</h1>
        <p class="text-sm text-slate-700 mt-1">Investigación sobre automejora autónoma de la IA, postura de Elon Musk y fuentes bibliográficas.</p>
    </div>

    <!-- Portada Editorial -->
    <section class="py-16 sm:py-24 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-4xl mx-auto text-center space-y-6">
            <span class="inline-block font-mono text-xs font-semibold uppercase tracking-[0.2em] text-copper border border-copper/40 px-4 py-1.5 rounded-full bg-copper/5">
                Futuro Cercano • Inteligencia Artificial
            </span>

            <h1 class="font-serif text-4xl sm:text-6xl font-bold text-forest leading-[1.12]">
                La Superinteligencia en la Era de la <span class="italic text-copper">Singularidad</span>
            </h1>

            <p class="text-base sm:text-xl text-forest/80 leading-relaxed max-w-3xl mx-auto">
                Imagina el instante exacto en que la Inteligencia Artificial deja de ser una simple herramienta programada por humanos y se vuelve tan avanzada que puede <strong>mejorarse a sí misma sin ayuda</strong>, dando lugar a una <strong>Superinteligencia</strong> millones de veces más lista que todas las mentes de la Tierra juntas.
            </p>

            <div class="flex flex-wrap justify-center gap-4 pt-4 no-print">
                <a href="#planteamiento" class="px-7 py-3 rounded-full bg-forest hover:bg-pine text-ivory font-semibold text-sm transition flex items-center gap-2">
                    <span>Leer Investigación</span>
                    <i class="fa-solid fa-arrow-down text-xs text-goldsoft"></i>
                </a>
                <a href="#guion-g" class="px-7 py-3 rounded-full botanic-card hover:border-copper text-forest font-semibold text-sm transition flex items-center gap-2">
                    <i class="fa-solid fa-microphone-lines text-copper"></i>
                    <span>Guion Avatar (≤ 2 min)</span>
                </a>
            </div>
        </div>
    </section>

    <div class="divider-copper max-w-4xl mx-auto opacity-50"></div>

    <!-- 01. Planteamiento en Tres Actos -->
    <section id="planteamiento" class="py-16 sm:py-20 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-12 text-center">
            <span class="font-mono text-xs text-copper uppercase tracking-widest">01 • Planteamiento</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-forest mt-2">De instrumento humano a mente autónoma</h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <article class="botanic-card rounded-3xl p-7 space-y-3">
                <span class="font-serif text-3xl text-copper/80 font-bold">I.</span>
                <h3 class="font-serif text-xl font-bold text-forest">Superar la herramienta</h3>
                <p class="text-sm text-forest/75 leading-relaxed">
                    La IA deja de limitarse a ejecutar instrucciones creadas manualmente y pasa a comprender, evaluar y rediseñar sus propios procesos de aprendizaje.
                </p>
            </article>

            <article class="botanic-card rounded-3xl p-7 space-y-3">
                <span class="font-serif text-3xl text-copper/80 font-bold">II.</span>
                <h3 class="font-serif text-xl font-bold text-forest">Automejora continua</h3>
                <p class="text-sm text-forest/75 leading-relaxed">
                    Sin depender de ayuda humana, cada versión optimiza la arquitectura de la siguiente, disparando una evolución acelerada y sin precedentes.
                </p>
            </article>

            <article class="botanic-card rounded-3xl p-7 space-y-3">
                <span class="font-serif text-3xl text-copper/80 font-bold">III.</span>
                <h3 class="font-serif text-xl font-bold text-forest">Superinteligencia</h3>
                <p class="text-sm text-forest/75 leading-relaxed">
                    Emerge una inteligencia millones de veces más lista que todas las mentes de la Tierra juntas, con capacidad para redefinir el futuro humano.
                </p>
            </article>
        </div>
    </section>

    <!-- 02. Selector Interactivo de Áreas de Impacto -->
    <section id="matriz-impacto" class="py-16 bg-sage/60 border-y border-forest/10 no-print">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-8">
                <span class="font-mono text-xs text-copper uppercase tracking-widest">02 • Explorador de Impacto</span>
                <h2 class="font-serif text-3xl font-bold text-forest mt-1">¿Dónde transformará todo la Superinteligencia?</h2>
            </div>

            <div class="flex flex-wrap justify-center gap-2.5 mb-8">
                <button onclick="seleccionarArea('ciencia')" id="area-ciencia" class="px-5 py-2.5 rounded-full text-xs sm:text-sm font-semibold bg-forest text-ivory cursor-pointer transition">
                    Ciencia y Medicina
                </button>
                <button onclick="seleccionarArea('economia')" id="area-economia" class="px-5 py-2.5 rounded-full text-xs sm:text-sm font-semibold botanic-card text-forest hover:border-copper cursor-pointer transition">
                    Economía y Trabajo
                </button>
                <button onclick="seleccionarArea('etica')" id="area-etica" class="px-5 py-2.5 rounded-full text-xs sm:text-sm font-semibold botanic-card text-forest hover:border-copper cursor-pointer transition">
                    Ética y Control Humano
                </button>
            </div>

            <div class="botanic-card rounded-3xl p-7 sm:p-10 grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
                <div class="md:col-span-2 flex justify-center">
                    <div class="w-16 h-16 rounded-2xl bg-sage text-forest flex items-center justify-center text-2xl">
                        <i id="area-icono" class="fa-solid fa-dna"></i>
                    </div>
                </div>
                <div class="md:col-span-10 space-y-2 text-center md:text-left">
                    <span id="area-etiqueta" class="font-mono text-xs text-copper font-semibold uppercase">Área: Ciencia y Medicina</span>
                    <h3 id="area-titulo" class="font-serif text-2xl font-bold text-forest">Descubrimientos que antes tomaban décadas</h3>
                    <p id="area-desc" class="text-sm sm:text-base text-forest/80 leading-relaxed">
                        Una Superinteligencia podría simular moléculas, diseñar nuevos tratamientos, encontrar curas para enfermedades complejas y acelerar avances en energía limpia en una fracción del tiempo humano.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- 03. Postura de Elon Musk -->
    <section id="musk-g" class="py-16 sm:py-20 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="bg-forest text-ivory rounded-3xl p-8 sm:p-12 grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-8 space-y-4">
                <span class="font-mono text-xs text-goldsoft uppercase tracking-widest">03 • Perspectiva Contemporánea</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold">Elon Musk: “Este avance ha llegado”</h2>
                <p class="text-ivory/85 text-sm sm:text-base leading-relaxed">
                    Empresarios tecnológicos como <strong>Elon Musk</strong> sostienen que la era de la Singularidad ya está en marcha. El acelerado aumento de la capacidad de cómputo y el surgimiento de sistemas capaces de razonar y escribir código de manera autónoma demuestran que estamos frente a un cambio histórico.
                </p>
            </div>
            <div class="lg:col-span-4 border border-goldsoft/40 bg-pine/70 rounded-2xl p-6 space-y-3 text-sm">
                <p class="flex items-center gap-2"><i class="fa-solid fa-compass text-goldsoft"></i><span>Aceleración exponencial real</span></p>
                <p class="flex items-center gap-2"><i class="fa-solid fa-compass text-goldsoft"></i><span>Autonomía en software y análisis</span></p>
                <p class="flex items-center gap-2"><i class="fa-solid fa-compass text-goldsoft"></i><span>Necesidad urgente de seguridad</span></p>
            </div>
        </div>
    </section>

    <!-- 04. Guion para Video con Avatar y Voz Clonada (Máx. 2 Minutos) -->
    <section id="guion-g" class="py-16 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 no-print">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
            <div>
                <span class="font-mono text-xs text-copper uppercase tracking-widest">04 • Video Explicativo</span>
                <h2 class="font-serif text-2xl sm:text-3xl font-bold text-forest mt-1">Guion para Avatar con Voz Clonada (≤ 2 Min)</h2>
                <p class="text-xs sm:text-sm text-forest/70 mt-1">
                    Duración estimada: ~1 minuto 40 segundos. Ideal para integrar con imágenes y videos de apoyo.
                </p>
            </div>
            <button onclick="copiarGuionG()" class="bg-copper hover:bg-[#b56c46] text-white font-semibold px-5 py-2.5 rounded-full text-xs sm:text-sm transition flex items-center gap-2 self-start sm:self-auto cursor-pointer">
                <i class="fa-regular fa-copy"></i>
                <span>Copiar Guion</span>
            </button>
        </div>

        <div id="texto-guion-g" class="botanic-card rounded-3xl p-6 sm:p-8 space-y-4 text-sm sm:text-base text-forest/85 leading-relaxed">
            <p><strong class="font-mono text-copper">[0:00 - 0:25]</strong> Imagina un punto en el futuro cercano llamado la Singularidad: el instante en que la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros y aprende a mejorarse a sí misma sin ayuda humana.</p>
            <p><strong class="font-mono text-copper">[0:25 - 0:55]</strong> Con cada mejora automática, su capacidad crece sin límite aparente. Así surge una Superinteligencia millones de veces más lista que todas las mentes de la Tierra juntas.</p>
            <p><strong class="font-mono text-copper">[0:55 - 1:25]</strong> Según empresarios tecnológicos como Elon Musk, este avance ya ha llegado. Esto abre oportunidades inmensas en ciencia y medicina, pero nos exige cuidar que siempre beneficie a la humanidad.</p>
            <p><strong class="font-mono text-copper">[1:25 - 1:40]</strong> Informarnos hoy sobre la Singularidad es clave para afrontar con sabiduría el futuro que ya comenzó.</p>
        </div>
    </section>

    <!-- 05. Fuentes de Información -->
    <section id="fuentes-g" class="py-16 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 border-t border-forest/15">
        <div class="mb-8">
            <span class="font-mono text-xs text-copper uppercase tracking-widest">05 • Referencias</span>
            <h2 class="font-serif text-2xl sm:text-3xl font-bold text-forest mt-1">Fuentes de Información</h2>
            <p class="text-xs sm:text-sm text-forest/70 mt-1">Incluidas automáticamente al exportar o guardar este documento en .PDF.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 text-sm text-forest/85">
            <div class="botanic-card p-5 rounded-2xl">
                <strong>1.</strong> Bostrom, N. (2014). <em>Superintelligence: Paths, Dangers, Strategies</em>. Oxford University Press.
            </div>
            <div class="botanic-card p-5 rounded-2xl">
                <strong>2.</strong> Vinge, V. (1993). <em>The Coming Technological Singularity</em>. NASA / Vision-21 Symposium.
            </div>
            <div class="botanic-card p-5 rounded-2xl">
                <strong>3.</strong> Kurzweil, R. (2005 / 2024). <em>The Singularity Is Near</em> y <em>The Singularity Is Nearer</em>. Viking.
            </div>
            <div class="botanic-card p-5 rounded-2xl">
                <strong>4.</strong> Good, I. J. (1965). <em>Speculations Concerning the First Ultraintelligent Machine</em>. Advances in Computers.
            </div>
            <div class="botanic-card p-5 rounded-2xl md:col-span-2">
                <strong>5.</strong> Musk, E. y reportes recientes sobre cómputo, IA avanzada y transición hacia la Superinteligencia (2024–2026).
            </div>
        </div>
    </section>

    <footer class="py-8 text-center text-xs font-mono text-forest/60 no-print">
        Órbita Singular • La Superinteligencia en la Era de la Singularidad (Edición G)
    </footer>

    <script>
        function notificarG(msg) {
            const box = document.getElementById('toast-g');
            const txt = document.getElementById('toast-g-msg');
            txt.textContent = msg;
            box.classList.remove('opacity-0', 'translate-y-6');
            setTimeout(() => {
                box.classList.add('opacity-0', 'translate-y-6');
            }, 3000);
        }

        function exportarPDF_G() {
            notificarG('Preparando documento para guardar en .PDF...');
            setTimeout(() => {
                window.print();
            }, 350);
        }

        function copiarGuionG() {
            const texto = document.getElementById('texto-guion-g').innerText;
            const area = document.createElement('textarea');
            area.value = texto;
            area.style.position = 'fixed';
            area.style.opacity = '0';
            document.body.appendChild(area);
            area.select();
            try {
                document.execCommand('copy');
                notificarG('Guion copiado para tu avatar.');
            } catch (e) {
                notificarG('No se pudo copiar el guion.');
            }
            document.body.removeChild(area);
        }

        const areas = {
            ciencia: {
                etiqueta: "Área: Ciencia y Medicina",
                titulo: "Descubrimientos que antes tomaban décadas",
                desc: "Una Superinteligencia podría simular moléculas, diseñar nuevos tratamientos, encontrar curas para enfermedades complejas y acelerar avances en energía limpia en una fracción del tiempo humano.",
                icono: "fa-dna"
            },
            economia: {
                etiqueta: "Área: Economía y Trabajo",
                titulo: "Transformación total de profesiones e industrias",
                desc: "La automatización de tareas cognitivas y de software redefinirá el empleo, exigiendo nuevas formas de educación, creatividad humana y distribución de la productividad.",
                icono: "fa-chart-line"
            },
            etica: {
                etiqueta: "Área: Ética y Control Humano",
                titulo: "El desafío del alineamiento seguro",
                desc: "Garantizar que una inteligencia millones de veces más lista que nosotros comparta valores humanos, sea transparente y actúe siempre en beneficio de la sociedad.",
                icono: "fa-scale-balanced"
            }
        };

        function seleccionarArea(clave) {
            const data = areas[clave];
            document.getElementById('area-etiqueta').textContent = data.etiqueta;
            document.getElementById('area-titulo').textContent = data.titulo;
            document.getElementById('area-desc').textContent = data.desc;
            document.getElementById('area-icono').className = `fa-solid ${data.icono}`;

            ['ciencia', 'economia', 'etica'].forEach((k) => {
                const btn = document.getElementById(`area-${k}`);
                if (k === clave) {
                    btn.className = "px-5 py-2.5 rounded-full text-xs sm:text-sm font-semibold bg-forest text-ivory cursor-pointer transition";
                } else {
                    btn.className = "px-5 py-2.5 rounded-full text-xs sm:text-sm font-semibold botanic-card text-forest hover:border-copper cursor-pointer transition";
                }
            });
        }
    </script>
</body>
</html>
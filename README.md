[index.html](https://github.com/user-attachments/files/36561115/index.html)
<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Portafolio Digital | Plan de Mantenimiento Predictivo – Estación Manitas</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Chart.js CDN -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <!-- Lucide Icons CDN -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'sans-serif'] },
          colors: {
            navy: '#0F172A',
            slateCorp: '#334155',
            accentCyan: '#0EA5E9',
            accentAmber: '#F59E0B',
            bgLight: '#F8FAFC'
          }
        }
      }
    }
  </script>

  <style>
    /* Sangría francesa para normas APA 7.ª edición */
    .apa-ref {
      padding-left: 2rem;
      text-indent: -2rem;
    }

    /* Animaciones sutiles al hacer scroll */
    .reveal {
      opacity: 0;
      transform: translateY(20px);
      transition: all 0.65s cubic-bezier(0.16, 1, 0.3, 1);
    }
    .reveal.active {
      opacity: 1;
      transform: translateY(0);
    }

    /* Estilos de Gantt */
    .gantt-grid {
      display: grid;
      grid-template-columns: 240px repeat(24, minmax(26px, 1fr));
      min-width: 880px;
    }
    .gantt-cell {
      border-right: 1px dashed rgba(148, 163, 184, 0.35);
    }

    /* Ocultar scrollbar en tabs móviles */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-bgLight text-slate-800 dark:bg-slate-950 dark:text-slate-100 transition-colors duration-300 antialiased">

  <!-- MENÚ DE NAVEGACIÓN FIJO -->
  <header class="fixed top-0 left-0 right-0 z-50 bg-white/90 dark:bg-slate-900/90 backdrop-blur-md border-b border-slate-200 dark:border-slate-800 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <a href="#portada" class="flex items-center gap-2.5 font-bold text-navy dark:text-white tracking-tight">
        <span class="w-9 h-9 rounded-lg bg-navy dark:bg-accentCyan text-white flex items-center justify-center shadow">
          <i data-lucide="activity" class="w-5 h-5"></i>
        </span>
        <span class="text-sm sm:text-base">Estación Manitas <span class="text-accentCyan">| PdM &amp; EAM</span></span>
      </a>

      <nav class="hidden md:flex items-center gap-6 text-sm font-medium text-slate-600 dark:text-slate-300">
        <a href="#portada" class="hover:text-accentCyan transition-colors">Portada</a>
        <a href="#introduccion" class="hover:text-accentCyan transition-colors">Introducción</a>
        <a href="#desarrollo" class="hover:text-accentCyan transition-colors">Desarrollo Técnico</a>
        <a href="#resultados" class="hover:text-accentCyan transition-colors">Resultados</a>
        <a href="#referencias" class="hover:text-accentCyan transition-colors">Referencias</a>
      </nav>

      <div class="flex items-center gap-2">
        <button id="themeToggle" aria-label="Cambiar tema claro/oscuro"
          class="p-2 rounded-lg border border-slate-200 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors text-slate-700 dark:text-slate-200">
          <i data-lucide="moon" id="iconMoon" class="w-4 h-4 block dark:hidden"></i>
          <i data-lucide="sun" id="iconSun" class="w-4 h-4 hidden dark:block"></i>
        </button>
        <button id="mobileMenuBtn" class="md:hidden p-2 rounded-lg border border-slate-200 dark:border-slate-700">
          <i data-lucide="menu" class="w-5 h-5"></i>
        </button>
      </div>
    </div>

    <!-- Menú Móvil -->
    <div id="mobileMenu" class="hidden md:hidden bg-white dark:bg-slate-900 border-b border-slate-200 dark:border-slate-800 px-4 py-3 space-y-2 text-sm font-medium">
      <a href="#portada" class="block py-1.5 hover:text-accentCyan">1. Portada y Presentación</a>
      <a href="#introduccion" class="block py-1.5 hover:text-accentCyan">2. Introducción</a>
      <a href="#desarrollo" class="block py-1.5 hover:text-accentCyan">3. Desarrollo Técnico</a>
      <a href="#resultados" class="block py-1.5 hover:text-accentCyan">4. Resultados y Recomendaciones</a>
      <a href="#referencias" class="block py-1.5 hover:text-accentCyan">5. Referencias (APA 7)</a>
    </div>
  </header>

  <main class="pt-16">

    <!-- 1. PORTADA Y PRESENTACIÓN (HERO) -->
    <section id="portada" class="relative overflow-hidden bg-navy text-white py-20 lg:py-28">
      <div class="absolute inset-0 opacity-15 pointer-events-none"
        style="background-image: radial-gradient(#0EA5E9 1px, transparent 1px); background-size: 28px 28px;"></div>
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
        <div class="grid lg:grid-cols-12 gap-10 items-center">
          <div class="lg:col-span-8 space-y-6">
            <div class="inline-flex flex-wrap items-center gap-2 text-xs font-semibold uppercase tracking-wider px-3 py-1.5 rounded-full bg-accentCyan/20 text-accentCyan border border-accentCyan/30">
              <span>Actividad 3.1 – Portafolio Digital</span>
              <span class="text-slate-400">•</span>
              <span>Gerencia en Mantenimiento</span>
            </div>

            <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight">
              Plan de Mantenimiento Predictivo e Integración con Sistema EAM <span class="text-accentCyan">(Infomante)</span>
            </h1>

            <p class="text-base sm:text-lg text-slate-300 max-w-3xl leading-relaxed">
              Sistema Motriz de la <strong class="text-white">Estación Manitas (TransMiCable)</strong>. Este portafolio digital consolida el diseño técnico y metodológico orientado a anticipar fallas funcionales en el equipo motriz crítico y establecer una ruta de integración práctica entre las inspecciones portátiles por rutas, el sistema EAM <strong class="text-white">Infomante</strong> y la analítica de confiabilidad en <strong class="text-white">Power BI</strong>.
            </p>

            <div class="pt-2 flex flex-wrap gap-3">
              <a href="#introduccion" class="inline-flex items-center gap-2 px-6 py-3 rounded-lg bg-accentCyan hover:bg-sky-400 text-navy font-bold text-sm transition-all shadow-lg shadow-accentCyan/20">
                Explorar Portafolio
                <i data-lucide="arrow-down-right" class="w-4 h-4"></i>
              </a>
              <a href="#desarrollo" class="inline-flex items-center gap-2 px-6 py-3 rounded-lg bg-slate-800 hover:bg-slate-700 text-white border border-slate-700 font-semibold text-sm transition-all">
                Ir a Desarrollo Técnico
                <i data-lucide="layers" class="w-4 h-4"></i>
              </a>
            </div>
          </div>

          <!-- Ficha del Autor -->
          <div class="lg:col-span-4 bg-slate-900/90 border border-slate-700/80 rounded-2xl p-6 shadow-2xl space-y-4">
            <div class="flex items-center gap-3 pb-4 border-b border-slate-700">
              <div class="w-12 h-12 rounded-xl bg-accentAmber/20 text-accentAmber flex items-center justify-center font-bold text-lg">
                FR
              </div>
              <div>
                <p class="text-xs text-slate-400 uppercase tracking-wider font-semibold">Presentado por</p>
                <h2 class="font-bold text-white text-base">Freddy Gonzalo Rojas Aguilar</h2>
                <p class="text-xs text-slate-400">C.C. 1098613641</p>
              </div>
            </div>
            <ul class="space-y-2.5 text-sm text-slate-300">
              <li class="flex items-start gap-2.5">
                <i data-lucide="graduation-cap" class="w-4 h-4 text-accentCyan mt-0.5 shrink-0"></i>
                <span>Especialización en Gerencia de Mantenimiento y Gestión de Activos</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i data-lucide="building-2" class="w-4 h-4 text-accentCyan mt-0.5 shrink-0"></i>
                <span>Universidad Santo Tomás (Seccional Tunja – Posgrado Virtual)</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i data-lucide="user-check" class="w-4 h-4 text-accentCyan mt-0.5 shrink-0"></i>
                <span>Docente: Ing. Edwin Giovanny Paipa Sanabria</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i data-lucide="calendar" class="w-4 h-4 text-accentCyan mt-0.5 shrink-0"></i>
                <span>14 de diciembre de 2026</span>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. INTRODUCCIÓN Y JUSTIFICACIÓN DEL EQUIPO CRÍTICO -->
    <section id="introduccion" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 lg:py-20 reveal">
      <div class="mb-10">
        <span class="text-xs font-bold uppercase tracking-widest text-accentCyan">02. Introducción</span>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-navy dark:text-white mt-1">Equipo Crítico y Justificación Operativa</h2>
        <p class="mt-3 text-slate-600 dark:text-slate-300 max-w-4xl leading-relaxed">
          El sistema de transporte público por cable urbano <strong>TransMiCable</strong> (teleférico monocable desembragable) acumula cerca de ocho años de operación continua y atravesó recientemente una transición de Operador y Mantenedor. Su modelo de gestión combina Mantenimiento Productivo Total (TPM) con rutinas preventivas y mediciones predictivas, liderado por la Dirección de Operaciones y Mantenimiento, la Jefatura de Mantenimiento, Ingeniería de Planeación e Ingeniería de Programación.
        </p>
      </div>

      <!-- Indicadores de Impacto -->
      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-4 mb-10">
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl p-5 shadow-sm">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-semibold text-slate-500 dark:text-slate-400 uppercase">Activo Crítico</span>
            <i data-lucide="cog" class="w-5 h-5 text-accentCyan"></i>
          </div>
          <p class="text-lg font-bold text-navy dark:text-white">Sistema Motriz</p>
          <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">Estación Manitas – TransMiCable</p>
        </div>

        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl p-5 shadow-sm">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-semibold text-slate-500 dark:text-slate-400 uppercase">Ahorro x Parada Evitada</span>
            <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-amber-100 text-amber-800 dark:bg-amber-900/40 dark:text-amber-300">Estimado</span>
          </div>
          <p class="text-2xl font-extrabold text-navy dark:text-white">$ 180M <span class="text-xs font-semibold text-slate-500">COP</span></p>
          <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">48 h de parálisis evitadas en reductor</p>
        </div>

        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl p-5 shadow-sm">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-semibold text-slate-500 dark:text-slate-400 uppercase">Ahorro en Repuestos</span>
            <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-amber-100 text-amber-800 dark:bg-amber-900/40 dark:text-amber-300">Estimado</span>
          </div>
          <p class="text-2xl font-extrabold text-navy dark:text-white">$ 32M <span class="text-xs font-semibold text-slate-500">COP/año</span></p>
          <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">+25% vida útil de rodamientos y aceite</p>
        </div>

        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl p-5 shadow-sm">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-semibold text-slate-500 dark:text-slate-400 uppercase">Operación Acumulada</span>
            <i data-lucide="clock" class="w-5 h-5 text-emerald-500"></i>
          </div>
          <p class="text-2xl font-extrabold text-navy dark:text-white">~8 años</p>
          <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">Servicio continuo urbano por cable</p>
        </div>
      </div>

      <!-- Subsistemas del Sistema Motriz -->
      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-5 mb-10">
        <div class="bg-white dark:bg-slate-900 rounded-xl border border-slate-200 dark:border-slate-800 p-5 hover:border-accentCyan transition-colors">
          <div class="w-10 h-10 rounded-lg bg-sky-100 dark:bg-sky-900/30 text-accentCyan flex items-center justify-center mb-3">
            <i data-lucide="zap" class="w-5 h-5"></i>
          </div>
          <h3 class="font-bold text-navy dark:text-white text-sm mb-1.5">Motor Eléctrico Principal</h3>
          <p class="text-xs text-slate-600 dark:text-slate-400 leading-relaxed">Motor trifásico generador de torque encargado de suministrar la potencia mecánica inicial al sistema.</p>
        </div>

        <div class="bg-white dark:bg-slate-900 rounded-xl border border-slate-200 dark:border-slate-800 p-5 hover:border-accentAmber transition-colors">
          <div class="w-10 h-10 rounded-lg bg-amber-100 dark:bg-amber-900/30 text-accentAmber flex items-center justify-center mb-3">
            <i data-lucide="settings" class="w-5 h-5"></i>
          </div>
          <h3 class="font-bold text-navy dark:text-white text-sm mb-1.5">Reductor Principal de Engranajes</h3>
          <p class="text-xs text-slate-600 dark:text-slate-400 leading-relaxed">Transmisión mecánica de alta relación sometida a cargas dinámicas continuas.</p>
        </div>

        <div class="bg-white dark:bg-slate-900 rounded-xl border border-slate-200 dark:border-slate-800 p-5 hover:border-accentCyan transition-colors">
          <div class="w-10 h-10 rounded-lg bg-indigo-100 dark:bg-indigo-900/30 text-indigo-500 flex items-center justify-center mb-3">
            <i data-lucide="disc" class="w-5 h-5"></i>
          </div>
          <h3 class="font-bold text-navy dark:text-white text-sm mb-1.5">Volante Motriz y Árboles</h3>
          <p class="text-xs text-slate-600 dark:text-slate-400 leading-relaxed">Acoplamiento con la polea motriz para el desplazamiento continuo del cable portador tractor.</p>
        </div>

        <div class="bg-white dark:bg-slate-900 rounded-xl border border-slate-200 dark:border-slate-800 p-5 hover:border-emerald-500 transition-colors">
          <div class="w-10 h-10 rounded-lg bg-emerald-100 dark:bg-emerald-900/30 text-emerald-500 flex items-center justify-center mb-3">
            <i data-lucide="cpu" class="w-5 h-5"></i>
          </div>
          <h3 class="font-bold text-navy dark:text-white text-sm mb-1.5">Convertidor de Frecuencia</h3>
          <p class="text-xs text-slate-600 dark:text-slate-400 leading-relaxed">Armario y tableros de potencia encargados de la regulación electrónica de velocidad y aceleración.</p>
        </div>
      </div>

      <!-- Necesidad de Integración -->
      <div class="bg-slate-100 dark:bg-slate-900/60 border-l-4 border-accentCyan rounded-r-xl p-6">
        <h3 class="font-bold text-navy dark:text-white text-base mb-2 flex items-center gap-2">
          <i data-lucide="link-2" class="w-5 h-5 text-accentCyan"></i>
          Propósito del Mantenimiento Predictivo e Integración con Infomante
        </h3>
        <p class="text-sm text-slate-700 dark:text-slate-300 leading-relaxed">
          Una falla funcional en el Sistema Motriz detiene la operación del sistema de transporte y compromete el cumplimiento contractual de disponibilidad. Integrar este programa predictivo con el sistema EAM <strong>Infomante</strong> resulta indispensable para centralizar la hoja de vida de los activos, transformar las desviaciones detectadas en campo en órdenes de trabajo trazables y alimentar de forma consistente los cálculos de <strong>MTBF</strong> y <strong>MTTR</strong> que actualmente se gestionan en <strong>Power BI</strong>.
        </p>
      </div>
    </section>

    <!-- 3. DESARROLLO TÉCNICO (TABS INTERACTIVOS) -->
    <section id="desarrollo" class="bg-white dark:bg-slate-900/50 border-y border-slate-200 dark:border-slate-800 py-16 lg:py-20 reveal">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-8">
          <span class="text-xs font-bold uppercase tracking-widest text-accentCyan">03. Desarrollo Técnico</span>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-navy dark:text-white mt-1">Arquitectura del Plan Predictivo</h2>
          <p class="mt-2 text-slate-600 dark:text-slate-300 text-sm">Dentro de las pestañas se encuentra el análisis FMEA, las técnicas seleccionadas, el cronograma a 24 semanas, la integración EAM y la planificación técnica.</p>
        </div>

        <!-- Botones de Pestañas -->
        <div class="flex overflow-x-auto no-scrollbar gap-2 border-b border-slate-200 dark:border-slate-700 pb-3 mb-8" role="tablist">
          <button data-tab="fmea" class="tab-btn active-tab shrink-0 px-4 py-2.5 rounded-lg text-sm font-semibold transition-all bg-navy text-white dark:bg-accentCyan dark:text-navy shadow-sm">
            3.1 Análisis FMEA
          </button>
          <button data-tab="tecnicas" class="tab-btn shrink-0 px-4 py-2.5 rounded-lg text-sm font-semibold transition-all bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700">
            3.2 Técnicas Predictivas
          </button>
          <button data-tab="gantt" class="tab-btn shrink-0 px-4 py-2.5 rounded-lg text-sm font-semibold transition-all bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700">
            3.3 Cronograma (Gantt)
          </button>
          <button data-tab="integracion" class="tab-btn shrink-0 px-4 py-2.5 rounded-lg text-sm font-semibold transition-all bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700">
            3.4 Integración EAM &amp; Flujo
          </button>
          <button data-tab="planificacion" class="tab-btn shrink-0 px-4 py-2.5 rounded-lg text-sm font-semibold transition-all bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700">
            3.5 Planificación Técnica
          </button>
        </div>

        <!-- PANEL 1: FMEA -->
        <div id="tab-fmea" class="tab-panel space-y-5">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <p class="text-sm text-slate-600 dark:text-slate-300">
              Cálculo del Número de Prioridad de Riesgo: <strong>RPN = Severidad (S) × Ocurrencia (O) × Detección (D)</strong> en escala de 1 a 10.
            </p>
            <div class="flex items-center gap-2">
              <div class="relative">
                <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3 top-2.5"></i>
                <input id="fmeaSearch" type="text" placeholder="Buscar componente o falla..."
                  class="pl-9 pr-3 py-2 text-xs rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-accentCyan" />
              </div>
              <select id="fmeaFilter" class="px-3 py-2 text-xs rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-accentCyan">
                <option value="all">Todos los RPN</option>
                <option value="high">Riesgo Alto (≥ 150)</option>
                <option value="mid">Riesgo Medio (&lt; 150)</option>
              </select>
            </div>
          </div>

          <div class="overflow-x-auto rounded-xl border border-slate-200 dark:border-slate-700 shadow-sm">
            <table class="w-full text-left text-sm">
              <thead class="bg-navy text-white text-xs uppercase tracking-wider">
                <tr>
                  <th class="px-4 py-3.5">Componente</th>
                  <th class="px-4 py-3.5">Modo de Falla</th>
                  <th class="px-4 py-3.5">Efecto Potencial</th>
                  <th class="px-3 py-3.5 text-center">S</th>
                  <th class="px-3 py-3.5 text-center">O</th>
                  <th class="px-3 py-3.5 text-center">D</th>
                  <th class="px-4 py-3.5 text-center">RPN</th>
                  <th class="px-4 py-3.5">Estrategia Predictiva Propuesta</th>
                </tr>
              </thead>
              <tbody id="fmeaBody" class="divide-y divide-slate-200 dark:divide-slate-700 bg-white dark:bg-slate-900">
                <!-- Se llena con JS para permitir filtros dinámicos -->
              </tbody>
            </table>
          </div>
          <p class="text-xs text-slate-500 dark:text-slate-400">
            * El <strong>Reductor Principal (RPN = 180)</strong> y el <strong>Motor Eléctrico Principal (RPN = 160)</strong> concentran el mayor riesgo operativo, por lo que demandan técnicas predictivas de mayor frecuencia y sensibilidad.
          </p>
        </div>

        <!-- PANEL 2: TÉCNICAS PREDICTIVAS -->
        <div id="tab-tecnicas" class="tab-panel hidden space-y-6">
          <p class="text-sm text-slate-600 dark:text-slate-300">
            El monitoreo se ejecuta mediante <strong>inspección por rutas con instrumentos portátiles calibrados</strong>, combinando tres técnicas complementarias y un programa de formación técnica en tres módulos (Análisis de Vibraciones, Tribología y Análisis de Lubricantes, y Termografía).
          </p>
          <div class="grid md:grid-cols-3 gap-6">
            <div class="rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/60 p-6 flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between mb-4">
                  <span class="p-2.5 rounded-lg bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300">
                    <i data-lucide="droplets" class="w-6 h-6"></i>
                  </span>
                  <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-800 dark:bg-emerald-900/40 dark:text-emerald-300">
                    c/ 1.000 h ≈ 5 semanas
                  </span>
                </div>
                <h3 class="text-lg font-bold text-navy dark:text-white mb-2">Análisis de partículas en aceite y grasa</h3>
                <p class="text-sm text-slate-600 dark:text-slate-300 leading-relaxed">
                  Permite detectar desgaste temprano en engranajes del <strong>reductor principal (RPN 180)</strong> y degradación de lubricante en el <strong>volante motriz (RPN 54)</strong> mediante toma de muestras representativas y control de viscosidad.
                </p>
              </div>
              <div class="mt-4 pt-3 border-t border-slate-200 dark:border-slate-700 text-xs text-slate-500 dark:text-slate-400">
                Ciclos en Gantt: Semanas 5, 10, 15 y 20
              </div>
            </div>

            <div class="rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/60 p-6 flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between mb-4">
                  <span class="p-2.5 rounded-lg bg-amber-100 text-amber-700 dark:bg-amber-900/40 dark:text-amber-300">
                    <i data-lucide="activity" class="w-6 h-6"></i>
                  </span>
                  <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-amber-100 text-amber-800 dark:bg-amber-900/40 dark:text-amber-300">
                    c/ 7 semanas
                  </span>
                </div>
                <h3 class="text-lg font-bold text-navy dark:text-white mb-2">Medición de impulsos de choque SPM</h3>
                <p class="text-sm text-slate-600 dark:text-slate-300 leading-relaxed">
                  Identifica defectos incipientes en pistas y elementos rodantes de los rodamientos de eje del <strong>motor principal (RPN 160)</strong>, <strong>reductor principal (RPN 180)</strong> y <strong>volante motriz (RPN 54)</strong>.
                </p>
              </div>
              <div class="mt-4 pt-3 border-t border-slate-200 dark:border-slate-700 text-xs text-slate-500 dark:text-slate-400">
                Ciclos en Gantt: Semanas 7, 14 y 21
              </div>
            </div>

            <div class="rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/60 p-6 flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between mb-4">
                  <span class="p-2.5 rounded-lg bg-orange-100 text-orange-700 dark:bg-orange-900/40 dark:text-orange-300">
                    <i data-lucide="thermometer" class="w-6 h-6"></i>
                  </span>
                  <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-orange-100 text-orange-800 dark:bg-orange-900/40 dark:text-orange-300">
                    c/ 24 semanas
                  </span>
                </div>
                <h3 class="text-lg font-bold text-navy dark:text-white mb-2">Inspección termográfica infrarroja</h3>
                <p class="text-sm text-slate-600 dark:text-slate-300 leading-relaxed">
                  Evalúa gradientes térmicos anómalos y puntos calientes en terminales de potencia del <strong>armario convertidor de frecuencia y tableros (RPN 72)</strong>, ajustando emisividad para prevenir disparos intempestivos.
                </p>
              </div>
              <div class="mt-4 pt-3 border-t border-slate-200 dark:border-slate-700 text-xs text-slate-500 dark:text-slate-400">
                Ciclo mayor en Gantt: Semana 24
              </div>
            </div>
          </div>
        </div>

        <!-- PANEL 3: GANTT A 24 SEMANAS -->
        <div id="tab-gantt" class="tab-panel hidden space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="font-bold text-navy dark:text-white text-base">Ciclo Completo de 24 Semanas – Estación Manitas</h3>
            <span class="text-xs text-slate-500 dark:text-slate-400">Desplace horizontalmente en pantallas pequeñas</span>
          </div>

          <div class="overflow-x-auto rounded-xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 p-4 shadow-sm">
            <div id="ganttContainer" class="gantt-grid text-xs">
              <!-- Generado dinámicamente por JS -->
            </div>
          </div>
          <p class="text-xs text-slate-500 dark:text-slate-400 italic">
            Fuente: Elaboración propia con frecuencias operativas del Sistema Motriz (Estación Manitas) y Ruta S3.
          </p>
        </div>

        <!-- PANEL 4: INTEGRACIÓN EAM & FLUJO -->
        <div id="tab-integracion" class="tab-panel hidden space-y-6">
          <p class="text-sm text-slate-600 dark:text-slate-300">
            La organización utiliza <strong>Infomante</strong> como sistema EAM/CMMS. Actualmente, las inspecciones portátiles aún no se conectan directamente a Infomante y los indicadores MTBF/MTTR se calculan en <strong>Power BI</strong>. Se propone una integración escalonada en 4 etapas que respeta la operación actual sin requerir sensores fijos inmediatos.
          </p>

          <!-- Diagrama de Flujo Interactivo -->
          <div class="grid md:grid-cols-4 gap-4 items-stretch">
            <div class="p-5 rounded-xl border-2 border-sky-600 bg-sky-50/70 dark:bg-sky-950/30 flex flex-col justify-between">
              <div>
                <div class="text-xs font-extrabold text-sky-700 dark:text-sky-400 mb-1">ETAPA 1</div>
                <h4 class="font-bold text-navy dark:text-white text-sm mb-2">1. CAPTURA EN CAMPO</h4>
                <ul class="text-xs text-slate-700 dark:text-slate-300 space-y-1.5 list-disc list-inside">
                  <li>Inspección por rutas (portátiles)</li>
                  <li>Aceite: c/5 sem</li>
                  <li>SPM: c/7 sem</li>
                  <li>Termografía: c/24 sem</li>
                </ul>
              </div>
            </div>

            <div class="p-5 rounded-xl border-2 border-sky-400 bg-sky-50/40 dark:bg-sky-900/20 flex flex-col justify-between">
              <div>
                <div class="text-xs font-extrabold text-sky-600 dark:text-sky-300 mb-1">ETAPA 2</div>
                <h4 class="font-bold text-navy dark:text-white text-sm mb-2">2. REGISTRO Y CARGA</h4>
                <ul class="text-xs text-slate-700 dark:text-slate-300 space-y-1.5 list-disc list-inside">
                  <li>Estandarización de datos</li>
                  <li>Plantilla estructurada (CSV)</li>
                  <li>Validación técnica</li>
                  <li>Asociación a código de activo</li>
                </ul>
              </div>
            </div>

            <div class="p-5 rounded-xl border-2 border-emerald-600 bg-emerald-50/60 dark:bg-emerald-950/30 flex flex-col justify-between">
              <div>
                <div class="text-xs font-extrabold text-emerald-700 dark:text-emerald-400 mb-1">ETAPA 3</div>
                <h4 class="font-bold text-navy dark:text-white text-sm mb-2">3. EAM INFOMANTE</h4>
                <ul class="text-xs text-slate-700 dark:text-slate-300 space-y-1.5 list-disc list-inside">
                  <li>Hoja de vida del equipo</li>
                  <li>Evaluación vs. umbrales</li>
                  <li>Emisión de OT (Preventiva / Correctiva)</li>
                </ul>
              </div>
            </div>

            <div class="p-5 rounded-xl border-2 border-pink-600 bg-pink-50/60 dark:bg-pink-950/30 flex flex-col justify-between">
              <div>
                <div class="text-xs font-extrabold text-pink-700 dark:text-pink-400 mb-1">ETAPA 4</div>
                <h4 class="font-bold text-navy dark:text-white text-sm mb-2">4. ANALÍTICA POWER BI</h4>
                <ul class="text-xs text-slate-700 dark:text-slate-300 space-y-1.5 list-disc list-inside">
                  <li>Cálculo MTBF y MTTR</li>
                  <li>Disponibilidad y PMP</li>
                  <li>Tendencias de condición</li>
                  <li>Mejora continua</li>
                </ul>
              </div>
            </div>
          </div>

          <!-- Regla de Decisión -->
          <div class="rounded-xl border-2 border-accentAmber bg-amber-50/70 dark:bg-amber-950/20 p-5 text-center">
            <h4 class="text-sm font-extrabold text-amber-700 dark:text-amber-400 uppercase tracking-wide mb-2 flex items-center justify-center gap-2">
              <i data-lucide="git-branch" class="w-4 h-4"></i>
              Regla de Decisión y Retroalimentación
            </h4>
            <div class="grid sm:grid-cols-2 gap-3 text-xs text-slate-700 dark:text-slate-200 max-w-3xl mx-auto">
              <div class="bg-white dark:bg-slate-900 rounded-lg p-3 border border-amber-200 dark:border-amber-800">
                <strong class="text-red-600 dark:text-red-400">Si lectura ≥ umbral de alerta FMEA:</strong><br/>Generar OT prioritaria en Infomante.
              </div>
              <div class="bg-white dark:bg-slate-900 rounded-lg p-3 border border-amber-200 dark:border-amber-800">
                <strong class="text-emerald-600 dark:text-emerald-400">Si condición normal:</strong><br/>Cerrar ruta en Infomante y actualizar histórico en Power BI.
              </div>
            </div>
          </div>
        </div>

        <!-- PANEL 5: PLANIFICACIÓN TÉCNICA -->
        <div id="tab-planificacion" class="tab-panel hidden">
          <div class="grid md:grid-cols-2 gap-5">
            <div class="p-5 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/50">
              <h4 class="font-bold text-navy dark:text-white text-sm mb-2 flex items-center gap-2">
                <span class="w-6 h-6 rounded-full bg-navy text-white dark:bg-accentCyan dark:text-navy text-xs flex items-center justify-center">1</span>
                Homologación de taxonomía en Infomante
              </h4>
              <p class="text-xs text-slate-600 dark:text-slate-300 leading-relaxed">
                Vincular cada punto de medición portátil al código único de activo definido en el Plan de Mantenimiento CEM: <strong>Centro de Operación → Área Operativa Estación Manitas → Proceso Sistema Motriz → Activo</strong>.
              </p>
            </div>

            <div class="p-5 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/50">
              <h4 class="font-bold text-navy dark:text-white text-sm mb-2 flex items-center gap-2">
                <span class="w-6 h-6 rounded-full bg-navy text-white dark:bg-accentCyan dark:text-navy text-xs flex items-center justify-center">2</span>
                Estandarización del registro de rutas
              </h4>
              <p class="text-xs text-slate-600 dark:text-slate-300 leading-relaxed">
                Definir una plantilla única de carga (formato tabular/CSV) para consolidar los resultados de SPM, laboratorio de aceite y termografía al cierre de cada ruta semanal.
              </p>
            </div>

            <div class="p-5 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/50">
              <h4 class="font-bold text-navy dark:text-white text-sm mb-2 flex items-center gap-2">
                <span class="w-6 h-6 rounded-full bg-navy text-white dark:bg-accentCyan dark:text-navy text-xs flex items-center justify-center">3</span>
                Reglas de decisión (triggers) y emisión de OTs
              </h4>
              <p class="text-xs text-slate-600 dark:text-slate-300 leading-relaxed">
                Configurar umbrales de alerta en Infomante según la severidad del FMEA; al superarse un límite, el Ingeniero de Planeación emite la Orden de Trabajo (preventiva o correctiva planificada) y el Ingeniero de Programación asigna la ventana de intervención.
              </p>
            </div>

            <div class="p-5 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/50">
              <h4 class="font-bold text-navy dark:text-white text-sm mb-2 flex items-center gap-2">
                <span class="w-6 h-6 rounded-full bg-navy text-white dark:bg-accentCyan dark:text-navy text-xs flex items-center justify-center">4</span>
                Conexión Infomante – Power BI
              </h4>
              <p class="text-xs text-slate-600 dark:text-slate-300 leading-relaxed">
                Estructurar la extracción periódica de tablas de Infomante (órdenes de trabajo cerradas, tiempos de parada, horas operativas y cumplimiento de rutas) hacia el modelo ya existente en Power BI para unificar MTBF, MTTR, Disponibilidad y PMP en un solo tablero.
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 4. RESULTADOS Y RECOMENDACIONES -->
    <section id="resultados" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 lg:py-20 reveal">
      <div class="mb-8 flex flex-col sm:flex-row sm:items-end justify-between gap-4">
        <div>
          <span class="text-xs font-bold uppercase tracking-widest text-accentCyan">04. Resultados y Recomendaciones</span>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-navy dark:text-white mt-1">Dashboard de KPIs y Viabilidad Económica</h2>
        </div>
        <div class="flex flex-wrap gap-2 text-xs font-semibold">
          <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-slate-200 text-slate-800 dark:bg-slate-800 dark:text-slate-200">
            <span class="w-2.5 h-2.5 rounded-full bg-slate-400"></span> Medición Real (Línea Base)
          </span>
          <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-sky-100 text-sky-800 dark:bg-sky-900/40 dark:text-sky-300">
            <span class="w-2.5 h-2.5 rounded-full bg-accentCyan"></span> Dato Estimado / Meta Esperada
          </span>
        </div>
      </div>

      <!-- Gráficos Chart.js -->
      <div class="grid md:grid-cols-2 gap-6 mb-10">
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl p-5 shadow-sm">
          <h3 class="font-bold text-navy dark:text-white text-sm mb-3">Disponibilidad del Activo (%)</h3>
          <div class="h-44"><canvas id="chartDisp"></canvas></div>
        </div>
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl p-5 shadow-sm">
          <h3 class="font-bold text-navy dark:text-white text-sm mb-3">Tiempo Medio Entre Fallas – MTBF (horas)</h3>
          <div class="h-44"><canvas id="chartMTBF"></canvas></div>
        </div>
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl p-5 shadow-sm">
          <h3 class="font-bold text-navy dark:text-white text-sm mb-3">Tiempo Medio de Reparación – MTTR (segundos)</h3>
          <div class="h-44"><canvas id="chartMTTR"></canvas></div>
        </div>
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl p-5 shadow-sm">
          <h3 class="font-bold text-navy dark:text-white text-sm mb-3">Cumplimiento Plan Predictivo – PMP (%)</h3>
          <div class="h-44"><canvas id="chartPMP"></canvas></div>
        </div>
      </div>

      <!-- Tabla de KPIs -->
      <div class="overflow-x-auto rounded-xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 shadow-sm mb-10">
        <table class="w-full text-left text-xs sm:text-sm">
          <thead class="bg-navy text-white uppercase text-xs">
            <tr>
              <th class="px-4 py-3">Indicador (KPI)</th>
              <th class="px-4 py-3">Fórmula de Cálculo</th>
              <th class="px-4 py-3">Línea Base (Real)</th>
              <th class="px-4 py-3">Meta Predictiva (Estimada)</th>
              <th class="px-4 py-3">Frecuencia</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-200 dark:divide-slate-800">
            <tr>
              <td class="px-4 py-3 font-semibold text-navy dark:text-white">Disponibilidad del Activo (A)</td>
              <td class="px-4 py-3 text-slate-600 dark:text-slate-400">[(Horas Operativas - Horas Parada) / Horas Operativas] × 100</td>
              <td class="px-4 py-3 font-bold">98,8 %</td>
              <td class="px-4 py-3 font-bold text-accentCyan">≥ 99,8 %</td>
              <td class="px-4 py-3">Diaria / Mensual</td>
            </tr>
            <tr>
              <td class="px-4 py-3 font-semibold text-navy dark:text-white">MTBF</td>
              <td class="px-4 py-3 text-slate-600 dark:text-slate-400">(Horas Operativas - Tiempo Fallas Funcionales) / N.º Detenciones</td>
              <td class="px-4 py-3 font-bold">4 horas</td>
              <td class="px-4 py-3 font-bold text-accentCyan">≥ 8 horas</td>
              <td class="px-4 py-3">Mensual (Power BI)</td>
            </tr>
            <tr>
              <td class="px-4 py-3 font-semibold text-navy dark:text-white">MTTR</td>
              <td class="px-4 py-3 text-slate-600 dark:text-slate-400">Tiempo Total de Paradas Correctivas / N.º Paradas por Fallas</td>
              <td class="px-4 py-3 font-bold">120 segundos</td>
              <td class="px-4 py-3 font-bold text-accentCyan">≤ 100 segundos</td>
              <td class="px-4 py-3">Mensual (Power BI)</td>
            </tr>
            <tr>
              <td class="px-4 py-3 font-semibold text-navy dark:text-white">Cumplimiento PMP</td>
              <td class="px-4 py-3 text-slate-600 dark:text-slate-400">(Tareas Predictivas Ejecutadas / Tareas Programadas) × 100</td>
              <td class="px-4 py-3 font-bold">99,0 %</td>
              <td class="px-4 py-3 font-bold text-accentCyan">100,0 %</td>
              <td class="px-4 py-3">Semanal</td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- Viabilidad Financiera -->
      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-4 mb-10">
        <div class="p-4 rounded-xl bg-slate-100 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
          <p class="text-xs font-semibold text-slate-500 uppercase">Inversión Inicial</p>
          <p class="text-xl font-extrabold text-navy dark:text-white mt-1">$ 8.000.000 COP</p>
          <p class="text-xs text-slate-500 mt-1">Servicios y certificación SPM</p>
        </div>
        <div class="p-4 rounded-xl bg-slate-100 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
          <p class="text-xs font-semibold text-slate-500 uppercase">Gasto Operativo Anual</p>
          <p class="text-xl font-extrabold text-navy dark:text-white mt-1">$ 18.000.000 COP</p>
          <p class="text-xs text-slate-500 mt-1">Calibración anual y servicios</p>
        </div>
        <div class="p-4 rounded-xl bg-emerald-50 dark:bg-emerald-950/30 border border-emerald-200 dark:border-emerald-800">
          <p class="text-xs font-semibold text-emerald-700 dark:text-emerald-400 uppercase">Mitigación Parada (48 h)</p>
          <p class="text-xl font-extrabold text-emerald-800 dark:text-emerald-300 mt-1">$ 180.000.000 COP</p>
          <p class="text-xs text-emerald-700/80 dark:text-emerald-400/80 mt-1">Beneficio potencial (Estimado)</p>
        </div>
        <div class="p-4 rounded-xl bg-sky-50 dark:bg-sky-950/30 border border-sky-200 dark:border-sky-800">
          <p class="text-xs font-semibold text-sky-700 dark:text-sky-400 uppercase">Ahorro Repuestos / Año</p>
          <p class="text-xl font-extrabold text-sky-800 dark:text-sky-300 mt-1">$ 32.000.000 COP</p>
          <p class="text-xs text-sky-700/80 dark:text-sky-400/80 mt-1">Extensión vida útil +25% (Estimado)</p>
        </div>
      </div>

      <!-- Análisis y Propuestas de Mejora -->
      <div class="grid md:grid-cols-2 gap-6">
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl p-6">
          <h3 class="font-bold text-navy dark:text-white text-base mb-3 flex items-center gap-2">
            <i data-lucide="alert-triangle" class="w-5 h-5 text-accentAmber"></i>
            Análisis de Tendencias y Dificultades
          </h3>
          <p class="text-sm text-slate-600 dark:text-slate-300 leading-relaxed">
            La línea base confirma un cumplimiento sólido del plan (PMP de 99,0 %) y una disponibilidad del 98,8 %, pero evidencia oportunidad de mejora en la confiabilidad entre fallas (MTBF de 4 horas) y en la respuesta correctiva (MTTR de 120 segundos). La principal dificultad operativa actual radica en la desconexión entre los colectores portátiles de campo e Infomante, lo que obliga a consolidar manualmente los hallazgos antes de reflejarlos en Power BI.
          </p>
        </div>

        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl p-6">
          <h3 class="font-bold text-navy dark:text-white text-base mb-3 flex items-center gap-2">
            <i data-lucide="trending-up" class="w-5 h-5 text-accentCyan"></i>
            Propuestas de Mejora
          </h3>
          <ul class="space-y-2.5 text-sm text-slate-600 dark:text-slate-300">
            <li class="flex items-start gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-accentCyan shrink-0 mt-0.5"></i><span>Implementar en una primera fase un flujo de carga estandarizado desde los equipos portátiles hacia Infomante.</span></li>
            <li class="flex items-start gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-accentCyan shrink-0 mt-0.5"></i><span>Integrar en Power BI las variables de condición (niveles SPM, partículas en aceite y deltas térmicos) junto al MTBF y MTTR.</span></li>
            <li class="flex items-start gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-accentCyan shrink-0 mt-0.5"></i><span>Revisar dinámicamente las frecuencias de inspección (5, 7 y 24 semanas) al completar los dos primeros ciclos de 24 semanas.</span></li>
            <li class="flex items-start gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-accentCyan shrink-0 mt-0.5"></i><span>Evaluar en una fase posterior la incorporación de monitoreo continuo en línea sobre el Reductor Principal (RPN 180) y el Motor Principal (RPN 160).</span></li>
          </ul>
        </div>
      </div>
    </section>

    <!-- 5. REFERENCIAS (APA 7.ª EDICIÓN) -->
    <section id="referencias" class="bg-white dark:bg-slate-900/50 border-t border-slate-200 dark:border-slate-800 py-16 reveal">
      <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-8">
          <span class="text-xs font-bold uppercase tracking-widest text-accentCyan">05. Referencias</span>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-navy dark:text-white mt-1">Fuentes Consultadas (Normas APA 7.ª ed.)</h2>
        </div>

        <div class="space-y-4 text-sm text-slate-700 dark:text-slate-300 leading-relaxed">
          <p class="apa-ref">Gulati, R. (2021). <em>Maintenance and reliability best practices</em> (3.ª ed.). Industrial Press.</p>
          <p class="apa-ref">Olarte C., W., Botero A., M., y Cañon A., B. (2010). Importancia del mantenimiento industrial dentro de los procesos de producción. <em>Scientia Et Technica</em>, 16(44), 354–356. <a href="https://www.redalyc.org/pdf/849/84917316066.pdf" target="_blank" class="text-accentCyan hover:underline break-all">https://www.redalyc.org/pdf/849/84917316066.pdf</a></p>
          <p class="apa-ref">Palmer, D. (2006). <em>Maintenance planning and scheduling handbook</em>. McGraw-Hill.</p>
          <p class="apa-ref">Rojas Aguilar, F. G. (2026). <em>Implementación integral de un programa de mantenimiento predictivo: Sistema TransMiCable – Estación Manitas</em> [Presentación técnica]. Universidad Santo Tomás.</p>
          <p class="apa-ref">TransMiCable. (2026). <em>Plan de mantenimiento componente electromecánico (CEM)</em>. Documento técnico interno de operación y mantenimiento.</p>
          <p class="apa-ref">Universidad Santo Tomás. (2025). <em>Ruta de aprendizaje S3: Gerencia de mantenimiento y gestión de activos</em> (Código EA-N-F-020). Campus Virtual.</p>
          <p class="apa-ref">Universidad Santo Tomás. (2025). <em>Libro guía: Gerencia de mantenimiento (EGMGA V2)</em>. Posgrado Virtual.</p>
        </div>
      </div>
    </section>

  </main>

  <!-- FOOTER CON DECLARACIÓN DE TRANSPARENCIA DE IA -->
  <footer class="bg-navy text-slate-300 py-8 border-t border-slate-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-3">
      <p class="text-xs text-slate-400 max-w-3xl mx-auto leading-relaxed">
        <strong>Declaración Transparente de Uso de Herramientas de IA:</strong> Se declara que la herramienta Gemini Notebook fue empleada como apoyo metodológico para estructurar el informe, organizar las tablas y generar los diagramas a partir de la información técnica, financiera y operativa suministrada por el autor. La maquetación web interactiva de este portafolio fue apoyada mediante herramientas de IA a partir del desarrollo y análisis original de Freddy Gonzalo Rojas Aguilar.
      </p>
      <p class="text-[11px] text-slate-500">
        © 2026 Freddy Gonzalo Rojas Aguilar • Universidad Santo Tomás • Gerencia en Mantenimiento
      </p>
    </div>
  </footer>

  <!-- BOTÓN VOLVER ARRIBA -->
  <button id="backToTop" aria-label="Volver arriba"
    class="fixed bottom-6 right-6 z-40 p-3 rounded-full bg-accentCyan text-navy shadow-lg opacity-0 pointer-events-none transition-all duration-300 hover:bg-sky-400">
    <i data-lucide="arrow-up" class="w-5 h-5"></i>
  </button>

  <script>
    // Inicializar Iconos Lucide
    lucide.createIcons();

    // Toggle Modo Oscuro / Claro
    const html = document.documentElement;
    document.getElementById('themeToggle').addEventListener('click', () => {
      html.classList.toggle('dark');
    });

    // Menú Móvil
    const mobileMenuBtn = document.getElementById('mobileMenuBtn');
    const mobileMenu = document.getElementById('mobileMenu');
    mobileMenuBtn.addEventListener('click', () => {
      mobileMenu.classList.toggle('hidden');
    });
    mobileMenu.querySelectorAll('a').forEach(link => {
      link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
    });

    // Animación Scroll Reveal
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) entry.target.classList.add('active');
      });
    }, { threshold: 0.1 });
    document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

    // Botón Volver Arriba
    const backToTop = document.getElementById('backToTop');
    window.addEventListener('scroll', () => {
      if (window.scrollY > 350) {
        backToTop.classList.remove('opacity-0', 'pointer-events-none');
      } else {
        backToTop.classList.add('opacity-0', 'pointer-events-none');
      }
    });
    backToTop.addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));

    // Sistema de Pestañas (Desarrollo Técnico)
    const tabBtns = document.querySelectorAll('.tab-btn');
    const tabPanels = document.querySelectorAll('.tab-panel');
    tabBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        const target = btn.dataset.tab;
        tabBtns.forEach(b => {
          b.className = 'tab-btn shrink-0 px-4 py-2.5 rounded-lg text-sm font-semibold transition-all bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700';
        });
        btn.className = 'tab-btn active-tab shrink-0 px-4 py-2.5 rounded-lg text-sm font-semibold transition-all bg-navy text-white dark:bg-accentCyan dark:text-navy shadow-sm';
        tabPanels.forEach(p => p.classList.add('hidden'));
        document.getElementById('tab-' + target).classList.remove('hidden');
      });
    });

    // Datos FMEA exactos del documento
    const fmeaData = [
      { comp: 'Reductor Principal', modo: 'Desgaste en engranajes', efecto: 'Ruido anormal, sobrecalentamiento y pérdida de transmisión de torque.', s: 9, o: 4, d: 5, rpn: 180, estrategia: 'Análisis de partículas en aceites y medición de impulsos SPM.' },
      { comp: 'Motor Principal', modo: 'Desgaste en rodamientos de eje', efecto: 'Vibración excesiva, desalineación y riesgo de enclavamiento.', s: 8, o: 5, d: 4, rpn: 160, estrategia: 'Medición de impulsos SPM.' },
      { comp: 'Convertidor Frecuencia', modo: 'Punto caliente en terminales de potencia', efecto: 'Disparo de protecciones eléctricas y detención intempestiva.', s: 8, o: 3, d: 3, rpn: 72, estrategia: 'Inspección termográfica infrarroja en armarios de control.' },
      { comp: 'Volante Motriz', modo: 'Desgaste en rodamientos de eje', efecto: 'Vibración de baja frecuencia y choque mecánico en arranques.', s: 9, o: 2, d: 3, rpn: 54, estrategia: 'Medición de impulsos SPM y análisis de grasa.' }
    ];

    function renderFMEA() {
      const q = document.getElementById('fmeaSearch').value.toLowerCase();
      const filter = document.getElementById('fmeaFilter').value;
      const body = document.getElementById('fmeaBody');
      body.innerHTML = '';

      fmeaData
        .filter(item => {
          const matchText = (item.comp + ' ' + item.modo + ' ' + item.efecto + ' ' + item.estrategia).toLowerCase().includes(q);
          const matchRpn = filter === 'all' || (filter === 'high' && item.rpn >= 150) || (filter === 'mid' && item.rpn < 150);
          return matchText && matchRpn;
        })
        .forEach(item => {
          const badge = item.rpn >= 150
            ? 'bg-red-100 text-red-700 dark:bg-red-900/40 dark:text-red-300'
            : 'bg-amber-100 text-amber-800 dark:bg-amber-900/40 dark:text-amber-300';
          body.innerHTML += `
            <tr class="hover:bg-slate-50 dark:hover:bg-slate-800/60 transition-colors">
              <td class="px-4 py-3 font-semibold text-navy dark:text-white">${item.comp}</td>
              <td class="px-4 py-3">${item.modo}</td>
              <td class="px-4 py-3 text-slate-600 dark:text-slate-300">${item.efecto}</td>
              <td class="px-3 py-3 text-center">${item.s}</td>
              <td class="px-3 py-3 text-center">${item.o}</td>
              <td class="px-3 py-3 text-center">${item.d}</td>
              <td class="px-4 py-3 text-center"><span class="px-2.5 py-1 rounded-full text-xs font-extrabold ${badge}">${item.rpn}</span></td>
              <td class="px-4 py-3 text-slate-600 dark:text-slate-300">${item.estrategia}</td>
            </tr>
          `;
        });
    }
    document.getElementById('fmeaSearch').addEventListener('input', renderFMEA);
    document.getElementById('fmeaFilter').addEventListener('change', renderFMEA);
    renderFMEA();

    // Renderizar Diagrama de Gantt (24 semanas)
    const ganttRows = [
      { label: 'Fase 1: Taxonomía y Activos en Infomante', weeks: [1, 2], color: 'bg-sky-700' },
      { label: 'Fase 1: Definición Umbrales FMEA y Flujo BI', weeks: [2, 3], color: 'bg-sky-700' },
      { label: 'Fase 2: Capacitación Mód. 1, 2 y 3 (PdM)', weeks: [2, 3, 4], color: 'bg-sky-400' },
      { label: 'Fase 2: Certificación Instrumentos Portátiles', weeks: [3, 4], color: 'bg-sky-400' },
      { label: 'Fase 3: Ruta Aceite (c/1.000 h ≈ 5 sem)', weeks: [5, 10, 15, 20], color: 'bg-emerald-600', tag: true },
      { label: 'Fase 3: Ruta Impulsos SPM (c/7 sem)', weeks: [7, 14, 21], color: 'bg-amber-500', tag: true },
      { label: 'Fase 3: Ruta Termografía IR (c/24 sem)', weeks: [24], color: 'bg-orange-600', tag: true },
      { label: 'Fase 4: Registro Infomante y OTs Condición', weeks: Array.from({ length: 20 }, (_, i) => i + 5), color: 'bg-slate-400 dark:bg-slate-500' },
      { label: 'Fase 4: Seguimiento KPIs en Power BI', weeks: Array.from({ length: 19 }, (_, i) => i + 6), color: 'bg-pink-500' }
    ];

    const ganttContainer = document.getElementById('ganttContainer');
    // Encabezado
    let ganttHTML = `<div class="font-bold text-navy dark:text-white py-2 pr-2 border-b border-slate-300 dark:border-slate-700">Actividad / Fase</div>`;
    for (let w = 1; w <= 24; w++) {
      ganttHTML += `<div class="text-center font-semibold text-slate-500 py-2 border-b border-slate-300 dark:border-slate-700">S${w}</div>`;
    }
    // Filas
    ganttRows.forEach(row => {
      ganttHTML += `<div class="py-2.5 pr-2 font-medium text-slate-700 dark:text-slate-200 border-b border-slate-100 dark:border-slate-800 truncate" title="${row.label}">${row.label}</div>`;
      for (let w = 1; w <= 24; w++) {
        const active = row.weeks.includes(w);
        ganttHTML += `<div class="gantt-cell flex items-center justify-center py-2 border-b border-slate-100 dark:border-slate-800">
          ${active ? `<span class="w-full h-5 ${row.color} rounded-sm flex items-center justify-center text-[10px] font-bold text-white" title="${row.label} - Semana ${w}">${row.tag ? 'S' + w : ''}</span>` : ''}
        </div>`;
      }
    });
    ganttContainer.innerHTML = ganttHTML;

    // Gráficos Chart.js (KPIs)
    const createBarChart = (id, baseline, target, unit, maxVal) => {
      new Chart(document.getElementById(id), {
        type: 'bar',
        data: {
          labels: ['Línea Base (Real)', 'Meta Esperada (Estimada)'],
          datasets: [{
            data: [baseline, target],
            backgroundColor: ['#94A3B8', '#0EA5E9'],
            borderRadius: 6,
            barThickness: 28
          }]
        },
        options: {
          indexAxis: 'y',
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { display: false },
            tooltip: {
              callbacks: {
                label: (ctx) => `${ctx.parsed.x} ${unit}`
              }
            }
          },
          scales: {
            x: {
              beginAtZero: true,
              max: maxVal,
              grid: { color: 'rgba(148,163,184,0.2)' },
              ticks: { color: '#64748B' }
            },
            y: {
              grid: { display: false },
              ticks: { color: '#64748B', font: { weight: '600', size: 11 } }
            }
          }
        }
      });
    };

    createBarChart('chartDisp', 98.8, 99.8, '%', 105);
    createBarChart('chartMTBF', 4, 8, 'h', 10);
    createBarChart('chartMTTR', 120, 100, 's', 140);
    createBarChart('chartPMP', 99.0, 100.0, '%', 105);
  </script>
</body>
</html>

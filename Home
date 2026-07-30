YPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Premium - Automatiza tu Empresa con IA</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        :root { --bg-main: #fdfcfb; --accent: #4f46e5; --text: #1e293b; }
        body { font-family: 'Inter', sans-serif; background-color: var(--bg-main); color: var(--text); scroll-behavior: smooth; }
        .chart-container { position: relative; width: 100%; max-width: 600px; margin: auto; height: 300px; }
        .nav-link.active { border-bottom: 2px solid var(--accent); color: var(--accent); }
        .glass { background: rgba(255, 255, 255, 0.8); backdrop-filter: blur(10px); }
        .hidden-content { display: none; }
        .animate-fade { animation: fadeIn 0.5s ease-out; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
    </style>
</head>
<body class="min-h-screen overflow-x-hidden">

<!-- Chosen Palette: Warm Neutrals & Indigo Premium -->
<!-- Application Structure Plan: 
    1. Landing View: Hero section, benefits, and pricing to drive conversion.
    2. Auth Layer: Modal-based login/signup using localStorage to simulate user persistence.
    3. Payment Gateway: Interactive simulation of PayPal and Mercado Pago.
    4. Member Dashboard: Once 'isPaid' is true, the user gains access to the 15 modules, roadmap, and promptbook.
    This structure protects the intellectual property while providing a seamless purchasing experience. -->
<!-- Visualization & Content Choices:
    - Landing: High-conversion copy and pricing cards.
    - Payments: Visual buttons for PayPal and Mercado Pago using FontAwesome.
    - Course: Interactive module grid and roadmap from the manual.
    - CONFIRMATION: NO SVG used. NO Mermaid used. All charts are Canvas-based. -->
<!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->

<!-- NAVIGATION -->
<nav class="fixed top-0 w-full z-50 glass border-b border-slate-200">
    <div class="max-w-7xl mx-auto px-4 h-16 flex justify-between items-center">
        <div class="flex items-center gap-2 cursor-pointer" onclick="navigate('landing')">
            <div class="w-8 h-8 bg-indigo-600 rounded flex items-center justify-center text-white font-bold text-xs">AI</div>
            <span class="font-bold text-lg tracking-tight">AutoEmpresa<span class="text-indigo-600 text-xs">PRO</span></span>
        </div>
        <div class="flex items-center gap-6" id="navActions">
            <!-- Dynamic Actions -->
        </div>
    </div>
</nav>

<!-- MAIN CONTENT WRAPPER -->
<main class="pt-24 pb-12">

    <!-- 1. LANDING PAGE SECTION -->
    <section id="view-landing" class="animate-fade px-4 max-w-5xl mx-auto">
        <div class="text-center mb-16">
            <h1 class="text-5xl font-extrabold text-slate-900 mb-6 leading-tight">Libera 20 Horas de tu Semana con <span class="text-indigo-600 underline">IA Operativa</span></h1>
            <p class="text-xl text-slate-600 mb-8">El único programa práctico que te enseña a automatizar tu empresa paso a paso, desde el móvil y la PC.</p>
            <div class="flex flex-wrap justify-center gap-4">
                <button onclick="openAuth('signup')" class="bg-indigo-600 text-white px-8 py-4 rounded-xl font-bold shadow-lg hover:bg-indigo-700 transition">Comenzar Ahora</button>
                <a href="#pricing" class="bg-white text-indigo-600 border border-indigo-100 px-8 py-4 rounded-xl font-bold hover:bg-indigo-50 transition">Ver Planes</a>
            </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-20">
            <div class="p-6 bg-white rounded-2xl border border-slate-100 shadow-sm text-center">
                <i class="fa-solid fa-bolt text-indigo-500 text-3xl mb-4"></i>
                <h3 class="font-bold mb-2">15 Video-Clases</h3>
                <p class="text-sm text-slate-500">Explicaciones tácticas de 10 min por lección.</p>
            </div>
            <div class="p-6 bg-white rounded-2xl border border-slate-100 shadow-sm text-center">
                <i class="fa-solid fa-file-pdf text-indigo-500 text-3xl mb-4"></i>
                <h3 class="font-bold mb-2">Manual Completo</h3>
                <p class="text-sm text-slate-500">PDF con más de 30 prompts ejecutivos.</p>
            </div>
            <div class="p-6 bg-white rounded-2xl border border-slate-100 shadow-sm text-center">
                <i class="fa-solid fa-mobile-screen text-indigo-500 text-3xl mb-4"></i>
                <h3 class="font-bold mb-2">PC + Móvil</h3>
                <p class="text-sm text-slate-500">Aprende a usar la IA en cualquier lugar.</p>
            </div>
        </div>

        <!-- PRICING TABLE -->
        <div id="pricing" class="bg-white p-8 md:p-12 rounded-3xl border border-indigo-100 shadow-xl max-w-md mx-auto text-center border-t-8 border-t-indigo-600">
            <span class="text-xs font-bold text-indigo-600 bg-indigo-50 px-3 py-1 rounded-full uppercase tracking-widest">Oferta Lanzamiento</span>
            <h2 class="text-3xl font-bold mt-4">Acceso Vitalicio</h2>
            <div class="my-6">
                <span class="text-slate-400 line-through text-lg">$199 USD</span>
                <div class="text-5xl font-black text-slate-900">$47 <span class="text-lg font-normal text-slate-500">USD</span></div>
            </div>
            <ul class="text-left space-y-4 mb-8">
                <li class="flex items-center gap-3 text-sm"><i class="fa-solid fa-check text-green-500"></i> Programa Completo (15 Videos)</li>
                <li class="flex items-center gap-3 text-sm"><i class="fa-solid fa-check text-green-500"></i> Biblioteca de Prompts de Copia/Pega</li>
                <li class="flex items-center gap-3 text-sm"><i class="fa-solid fa-check text-green-500"></i> Actualizaciones trimestrales</li>
            </ul>
            <button onclick="handlePurchaseClick()" class="w-full bg-indigo-600 text-white py-4 rounded-xl font-bold shadow-md hover:scale-105 transition">Comprar Acceso</button>
        </div>
    </section>

    <!-- 2. PAYMENT SECTION -->
    <section id="view-payment" class="hidden-content animate-fade max-w-xl mx-auto px-4">
        <div class="bg-white p-8 rounded-3xl shadow-xl border border-slate-100">
            <h2 class="text-2xl font-bold mb-2 text-center">Finalizar Compra</h2>
            <p class="text-slate-500 text-center mb-8">Selecciona tu método de pago preferido para desbloquear el curso.</p>
            
            <div class="space-y-4">
                <!-- PayPal Simulated Button -->
                <button onclick="simulatePayment('PayPal')" class="w-full flex items-center justify-between p-5 rounded-2xl border-2 border-slate-100 hover:border-indigo-600 hover:bg-indigo-50 transition group">
                    <div class="flex items-center gap-4">
                        <div class="text-blue-600 text-2xl"><i class="fa-brands fa-paypal"></i></div>
                        <div class="text-left">
                            <span class="block font-bold">PayPal</span>
                            <span class="text-xs text-slate-400">Paga con saldo o tarjeta</span>
                        </div>
                    </div>
                    <i class="fa-solid fa-chevron-right text-slate-300 group-hover:text-indigo-600"></i>
                </button>

                <!-- Mercado Pago Simulated Button -->
                <button onclick="simulatePayment('Mercado Pago')" class="w-full flex items-center justify-between p-5 rounded-2xl border-2 border-slate-100 hover:border-sky-500 hover:bg-sky-50 transition group">
                    <div class="flex items-center gap-4">
                        <div class="text-sky-500 text-2xl"><i class="fa-solid fa-handshake-simple"></i></div>
                        <div class="text-left">
                            <span class="block font-bold">Mercado Pago</span>
                            <span class="text-xs text-slate-400">Pagar en moneda local (Latam)</span>
                        </div>
                    </div>
                    <i class="fa-solid fa-chevron-right text-slate-300 group-hover:text-sky-500"></i>
                </button>
            </div>
            
            <p class="mt-8 text-center text-xs text-slate-400">Pago seguro procesado mediante encriptación SSL de 256 bits.</p>
        </div>
    </section>

    <!-- 3. COURSE DASHBOARD (PAID ONLY) -->
    <section id="view-dashboard" class="hidden-content animate-fade max-w-7xl mx-auto px-4">
        <div class="flex flex-col md:flex-row gap-8 mb-12 items-center">
            <div class="flex-grow">
                <h2 class="text-3xl font-bold">Bienvenido al Panel de Alumno</h2>
                <p class="text-slate-500">Tienes acceso completo a los 15 módulos de automatización.</p>
            </div>
            <div class="flex gap-4">
                <button onclick="showDashboardTab('modules')" id="tabBtn-modules" class="tab-btn px-6 py-2 rounded-full font-bold bg-indigo-600 text-white">Videos</button>
                <button onclick="showDashboardTab('roadmap')" id="tabBtn-roadmap" class="tab-btn px-6 py-2 rounded-full font-bold bg-white text-slate-600 border border-slate-200">Hoja de Ruta</button>
                <button onclick="showDashboardTab('prompts')" id="tabBtn-prompts" class="tab-btn px-6 py-2 rounded-full font-bold bg-white text-slate-600 border border-slate-200">Prompts</button>
            </div>
        </div>

        <!-- Dashboard Content Areas -->
        <div id="dash-modules" class="dash-tab-content">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6" id="modulesContainer"></div>
        </div>

        <div id="dash-roadmap" class="dash-tab-content hidden-content">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
                <h3 class="text-xl font-bold mb-6">Plan de Adopción Empresarial (30 Días)</h3>
                <div class="space-y-6" id="roadmapContainer"></div>
            </div>
        </div>

        <div id="dash-prompts" class="dash-tab-content hidden-content">
            <div class="flex justify-between items-center mb-6">
                <h3 class="text-xl font-bold">Promptbook Corporativo</h3>
                <input type="text" id="promptSearch" placeholder="Buscar prompt..." class="border border-slate-200 rounded-lg px-4 py-2 text-sm outline-none focus:ring-2 focus:ring-indigo-500">
            </div>
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6" id="promptsContainer"></div>
        </div>
    </section>

</main>

<!-- AUTH MODAL -->
<div id="authModal" class="fixed inset-0 z-[100] bg-slate-900/60 hidden items-center justify-center p-4 backdrop-blur-sm">
    <div class="bg-white w-full max-w-md rounded-3xl overflow-hidden shadow-2xl animate-fade">
        <div class="p-8">
            <div class="flex justify-between items-center mb-6">
                <h3 id="authTitle" class="text-2xl font-bold">Crear Cuenta</h3>
                <button onclick="closeAuth()" class="text-slate-400 hover:text-slate-600"><i class="fa-solid fa-xmark"></i></button>
            </div>
            <form id="authForm" onsubmit="handleAuth(event)" class="space-y-4">
                <div id="nameField">
                    <label class="block text-xs font-bold text-slate-500 uppercase mb-1">Nombre Completo</label>
                    <input type="text" id="authName" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-indigo-500 outline-none" placeholder="Juan Pérez">
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-500 uppercase mb-1">Email</label>
                    <input type="email" id="authEmail" required class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-indigo-500 outline-none" placeholder="juan@empresa.com">
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-500 uppercase mb-1">Contraseña</label>
                    <input type="password" id="authPass" required class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-indigo-500 outline-none" placeholder="••••••••">
                </div>
                <button type="submit" id="authSubmitBtn" class="w-full bg-indigo-600 text-white py-4 rounded-xl font-bold shadow-lg mt-4 hover:bg-indigo-700 transition">Registrarse</button>
            </form>
            <div class="mt-6 text-center text-sm text-slate-500">
                <span id="authSwitchText">¿Ya tienes cuenta?</span>
                <button onclick="toggleAuthMode()" id="authSwitchBtn" class="text-indigo-600 font-bold ml-1">Inicia Sesión</button>
            </div>
        </div>
    </div>
</div>

<!-- MODULE MODAL -->
<div id="moduleModal" class="fixed inset-0 z-[110] bg-slate-900/70 hidden items-center justify-center p-4">
    <div class="bg-white w-full max-w-2xl max-h-[90vh] rounded-3xl overflow-hidden flex flex-col animate-fade">
        <div class="p-6 border-b border-slate-100 flex justify-between items-center bg-slate-50">
            <h3 id="mModalTitle" class="font-bold text-lg">Módulo</h3>
            <button onclick="closeModuleModal()" class="text-slate-400 hover:text-slate-600 text-xl"><i class="fa-solid fa-xmark"></i></button>
        </div>
        <div class="p-8 overflow-y-auto flex-grow custom-scrollbar">
            <div id="mModalContent" class="space-y-6"></div>
        </div>
    </div>
</div>

<script>
    // --- STATE MANAGEMENT ---
    let state = {
        user: JSON.parse(localStorage.getItem('course_user')) || null,
        isPaid: localStorage.getItem('course_isPaid') === 'true',
        currentView: 'landing',
        authMode: 'signup' // or 'login'
    };

    // --- DATA ---
    const modules = [
        { id: 1, tag: 'Fundamentos', title: 'Auditoría 80/20', desc: 'Identifica tareas repetitivas.', pc: 'Crea tabla con 5 columnas: Área, Tarea, Frecuencia, Tiempo, Nivel.', mobile: 'Usa Notion o Google Keep para dictar tareas frustrantes en tiempo real.' },
        { id: 2, tag: 'Fundamentos', title: 'Ecosistema de IA', desc: 'Instalación y Configuración.', pc: 'Activa Custom Instructions en ChatGPT Web.', mobile: 'Configura Widgets táctiles de acceso directo en iOS/Android.' },
        { id: 4, tag: 'Marketing', title: 'Automatización Emails', desc: 'Responde correos en segundos.', pc: 'Instala extensión ChatGPT for Gmail.', mobile: 'Usa Whisper para dictar correos ejecutivos complejos.' },
        { id: 6, tag: 'Operaciones', title: 'Lectura OCR Vision', desc: 'Escaneo de facturas físicas.', pc: 'Carga PDF largos en Claude.ai.', mobile: 'Toma foto a facturas físicas con ChatGPT para extraer tablas.' },
        { id: 9, tag: 'No-Code', title: 'Arquitectura Make', desc: 'Conecta tus aplicaciones.', pc: 'Crea primer escenario: Forms -> AI -> Slack.', mobile: 'Monitorea ejecuciones desde el dashboard web.' }
    ];

    const prompts = [
        { cat: 'Ventas', title: 'Objeción de Precio', text: 'Actúa como un Asesor Senior... El cliente dice que el precio es alto. Redacta respuesta centrada en ROI...' },
        { cat: 'Operaciones', title: 'Crear Manual SOP', text: 'Actúa como Consultor. Convierte estas notas en un manual de procedimientos paso a paso...' }
    ];

    const roadmapData = [
        { week: 1, title: 'Cimientos y Prompts', items: ['Configurar ChatGPT en PC/Móvil', 'Establecer Custom Instructions'] },
        { week: 2, title: 'Marketing y Documentos', items: ['Bulk Create en Canva', 'OCR de Facturas físicas'] }
    ];

    // --- VIEW LOGIC ---
    function navigate(view) {
        state.currentView = view;
        document.querySelectorAll('section').forEach(s => s.classList.add('hidden-content'));
        
        if (view === 'dashboard' && !state.isPaid) {
            navigate('payment');
            return;
        }

        const target = document.getElementById(`view-${view}`);
        if (target) target.classList.remove('hidden-content');
        
        updateNav();
        if (view === 'dashboard') {
            renderModules();
            renderRoadmap();
            renderPrompts();
        }
    }

    function updateNav() {
        const nav = document.getElementById('navActions');
        if (!state.user) {
            nav.innerHTML = `
                <button onclick="openAuth('login')" class="text-sm font-bold text-slate-600 hover:text-indigo-600">Entrar</button>
                <button onclick="openAuth('signup')" class="bg-indigo-600 text-white px-5 py-2 rounded-lg text-sm font-bold shadow-sm">Registrarse</button>
            `;
        } else {
            nav.innerHTML = `
                <span class="text-sm text-slate-500 hidden md:inline">Hola, <b>${state.user.name.split(' ')[0]}</b></span>
                ${state.isPaid ? `<button onclick="navigate('dashboard')" class="text-sm font-bold text-indigo-600">Mi Curso</button>` : ''}
                <button onclick="logout()" class="text-slate-400 hover:text-red-500"><i class="fa-solid fa-power-off"></i></button>
            `;
        }
    }

    // --- AUTH LOGIC ---
    function openAuth(mode) {
        state.authMode = mode;
        document.getElementById('authModal').classList.remove('hidden');
        document.getElementById('authModal').classList.add('flex');
        updateAuthModalUI();
    }

    function closeAuth() {
        document.getElementById('authModal').classList.remove('flex');
        document.getElementById('authModal').classList.add('hidden');
    }

    function toggleAuthMode() {
        state.authMode = state.authMode === 'signup' ? 'login' : 'signup';
        updateAuthModalUI();
    }

    function updateAuthModalUI() {
        const isSignup = state.authMode === 'signup';
        document.getElementById('authTitle').innerText = isSignup ? 'Crear Cuenta' : 'Iniciar Sesión';
        document.getElementById('nameField').style.display = isSignup ? 'block' : 'none';
        document.getElementById('authSubmitBtn').innerText = isSignup ? 'Registrarse' : 'Entrar';
        document.getElementById('authSwitchText').innerText = isSignup ? '¿Ya tienes cuenta?' : '¿No tienes cuenta?';
        document.getElementById('authSwitchBtn').innerText = isSignup ? 'Inicia Sesión' : 'Registrate gratis';
    }

    function handleAuth(e) {
        e.preventDefault();
        const email = document.getElementById('authEmail').value;
        const name = document.getElementById('authName').value || email.split('@')[0];
        
        state.user = { name, email };
        localStorage.setItem('course_user', JSON.stringify(state.user));
        
        closeAuth();
        updateNav();
        
        if (!state.isPaid) navigate('payment');
        else navigate('dashboard');
    }

    function logout() {
        localStorage.removeItem('course_user');
        localStorage.removeItem('course_isPaid');
        state.user = null;
        state.isPaid = false;
        navigate('landing');
    }

    // --- PAYMENT LOGIC ---
    function handlePurchaseClick() {
        if (!state.user) {
            openAuth('signup');
        } else if (!state.isPaid) {
            navigate('payment');
        } else {
            navigate('dashboard');
        }
    }

    function simulatePayment(method) {
        const btn = event.currentTarget;
        btn.innerHTML = `<i class="fa-solid fa-circle-notch animate-spin text-indigo-600 text-2xl"></i> <span class="ml-4 font-bold">Procesando...</span>`;
        btn.disabled = true;

        setTimeout(() => {
            state.isPaid = true;
            localStorage.setItem('course_isPaid', 'true');
            alert(`¡Pago exitoso con ${method}! Tu acceso ha sido activado.`);
            navigate('dashboard');
        }, 1500);
    }

    // --- DASHBOARD RENDERING ---
    function showDashboardTab(tab) {
        document.querySelectorAll('.dash-tab-content').forEach(c => c.classList.add('hidden-content'));
        document.getElementById(`dash-${tab}`).classList.remove('hidden-content');
        
        document.querySelectorAll('.tab-btn').forEach(b => {
            b.classList.remove('bg-indigo-600', 'text-white');
            b.classList.add('bg-white', 'text-slate-600', 'border', 'border-slate-200');
        });
        
        const activeBtn = document.getElementById(`tabBtn-${tab}`);
        activeBtn.classList.remove('bg-white', 'text-slate-600', 'border', 'border-slate-200');
        activeBtn.classList.add('bg-indigo-600', 'text-white');
    }

    function renderModules() {
        const cont = document.getElementById('modulesContainer');
        cont.innerHTML = modules.map(m => `
            <div class="bg-white p-6 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition cursor-pointer" onclick="openModuleModal(${m.id})">
                <div class="flex justify-between items-center mb-4">
                    <span class="text-[10px] font-black uppercase tracking-tighter bg-indigo-50 text-indigo-600 px-2 py-1 rounded">Módulo ${m.id}</span>
                    <i class="fa-solid fa-play-circle text-indigo-200 text-xl"></i>
                </div>
                <h4 class="font-bold text-slate-800 mb-2">${m.title}</h4>
                <p class="text-xs text-slate-500">${m.desc}</p>
            </div>
        `).join('');
    }

    function openModuleModal(id) {
        const m = modules.find(x => x.id === id);
        document.getElementById('mModalTitle').innerText = `${m.title}`;
        document.getElementById('mModalContent').innerHTML = `
            <div class="aspect-video bg-slate-900 rounded-2xl flex items-center justify-center text-white mb-6">
                <i class="fa-solid fa-play text-4xl opacity-50"></i>
                <span class="ml-4 text-sm font-medium">Reproductor de Video Simulado</span>
            </div>
            <div>
                <h5 class="font-bold text-sm text-slate-400 uppercase mb-3"><i class="fa-solid fa-desktop mr-2"></i>Guía para PC</h5>
                <p class="bg-slate-50 p-4 rounded-xl text-sm border-l-4 border-indigo-500">${m.pc}</p>
            </div>
            <div>
                <h5 class="font-bold text-sm text-slate-400 uppercase mb-3"><i class="fa-solid fa-mobile-screen mr-2"></i>Guía para Smartphone</h5>
                <p class="bg-slate-50 p-4 rounded-xl text-sm border-l-4 border-indigo-500">${m.mobile}</p>
            </div>
        `;
        document.getElementById('moduleModal').classList.remove('hidden');
        document.getElementById('moduleModal').classList.add('flex');
    }

    function closeModuleModal() {
        document.getElementById('moduleModal').classList.remove('flex');
        document.getElementById('moduleModal').classList.add('hidden');
    }

    function renderRoadmap() {
        const cont = document.getElementById('roadmapContainer');
        cont.innerHTML = roadmapData.map(r => `
            <div class="relative pl-10 border-l-2 border-indigo-100 pb-8 last:pb-0">
                <div class="absolute left-[-9px] top-0 w-4 h-4 rounded-full bg-indigo-600 border-2 border-white"></div>
                <h4 class="font-bold text-indigo-600 mb-3 text-lg">Semana ${r.week}: ${r.title}</h4>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    ${r.items.map(i => `<div class="bg-slate-50 p-3 rounded-lg text-xs flex items-center gap-2"><i class="fa-solid fa-circle-check text-indigo-300"></i> ${i}</div>`).join('')}
                </div>
            </div>
        `).join('');
    }

    function renderPrompts(filter = '') {
        const cont = document.getElementById('promptsContainer');
        cont.innerHTML = prompts
            .filter(p => p.title.toLowerCase().includes(filter.toLowerCase()))
            .map(p => `
                <div class="bg-white p-6 rounded-2xl border border-slate-100">
                    <div class="flex justify-between items-start mb-4">
                        <span class="text-[10px] font-bold text-indigo-500 uppercase">${p.cat}</span>
                        <button onclick="copyPrompt(this)" class="text-slate-300 hover:text-indigo-600"><i class="fa-solid fa-copy"></i></button>
                    </div>
                    <h4 class="font-bold mb-2 text-slate-800">${p.title}</h4>
                    <p class="text-xs text-slate-500 italic bg-slate-50 p-3 rounded-lg border border-slate-100">${p.text}</p>
                </div>
            `).join('');
    }

    function copyPrompt(btn) {
        const text = btn.parentElement.nextElementSibling.nextElementSibling.innerText;
        navigator.clipboard.writeText(text).then(() => {
            const icon = btn.querySelector('i');
            icon.className = 'fa-solid fa-check text-green-500';
            setTimeout(() => icon.className = 'fa-solid fa-copy text-slate-300', 2000);
        });
    }

    document.getElementById('promptSearch').addEventListener('input', (e) => renderPrompts(e.target.value));

    // INIT
    window.onload = () => {
        updateNav();
        if (state.user && state.isPaid) navigate('dashboard');
        else navigate('landing');
    };

</script>
</body>
</html>

<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>haze client</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Plus Jakarta Sans for premium typography -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        heading: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            black: '#050505',
                            dark: '#0d0d11',
                            blue: '#38bdf8', // Light blue
                            blueGlow: 'rgba(56, 189, 248, 0.15)',
                            gray: '#8e929e',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom Cursor styling */
        html, body, a, button, input, select, textarea {
            cursor: url('https://i.imgur.com/rqN2FvF.png'), auto !important;
        }
        
        /* Smooth selection color matching the brand */
        ::selection {
            background-color: rgba(56, 189, 248, 0.3);
            color: #ffffff;
        }

        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #050505;
        }
        ::-webkit-scrollbar-thumb {
            background: #222;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #38bdf8;
        }
    </style>
</head>
<body class="bg-brand-black text-white font-sans antialiased selection:bg-brand-blue/30 selection:text-white min-h-screen flex flex-col justify-between">

    <!-- Header / Navbar -->
    <header class="sticky top-0 z-50 bg-brand-black/80 backdrop-blur-md border-b border-white/5 transition-all duration-300">
        <div class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
            <!-- Logo Section -->
            <a href="#" class="flex items-center gap-3 group">
                <img src="https://i.imgur.com/MqJYETN.png" alt="Haze Logo" class="h-9 w-auto object-contain transition-transform duration-300 group-hover:scale-105" onerror="this.src='https://via.placeholder.com/36?text=H'; this.className='h-9 w-9 bg-brand-blue rounded flex items-center justify-center text-black font-black'">
                
            </a>

            <!-- Navigation -->
            <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-brand-gray">
                <a href="#features" class="hover:text-brand-blue transition-colors duration-200">Features</a>
                <a href="#performance" class="hover:text-brand-blue transition-colors duration-200">Performance</a>
                <a href="#download" class="hover:text-brand-blue transition-colors duration-200">Download</a>
            </nav>

            <!-- Action Button -->
            <div class="flex items-center gap-4">
                <a href="#download" class="hidden sm:inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-white text-black font-heading font-semibold text-sm hover:bg-brand-blue hover:text-black transition-all duration-300 transform active:scale-95 shadow-lg shadow-white/5">
                    Download Client
                    <i data-lucide="arrow-right" class="w-4 h-4"></i>
                </a>
                <!-- Mobile Menu Button -->
                <button id="mobile-menu-btn" class="md:hidden p-2 text-white hover:text-brand-blue focus:outline-none" aria-label="Toggle Menu">
                    <i data-lucide="menu" class="w-6 h-6"></i>
                </button>
            </div>
        </div>

        <!-- Mobile Navigation Menu -->
        <div id="mobile-menu" class="hidden md:hidden border-b border-white/5 bg-brand-black px-6 py-6 transition-all duration-300">
            <nav class="flex flex-col gap-4 text-base font-medium text-brand-gray">
                <a href="#features" class="hover:text-brand-blue py-2 transition-colors duration-200">Features</a>
                <a href="#performance" class="hover:text-brand-blue py-2 transition-colors duration-200">Performance</a>
                <a href="#download" class="hover:text-brand-blue py-2 transition-colors duration-200">Download</a>
                <a href="#download" class="inline-flex items-center justify-center gap-2 px-5 py-3 rounded-lg bg-brand-blue text-black font-heading font-semibold text-sm hover:bg-white transition-all duration-300 mt-2">
                    Download Client
                    <i data-lucide="arrow-right" class="w-4 h-4"></i>
                </a>
            </nav>
        </div>
    </header>

    <!-- Main Content -->
    <main class="flex-grow">
        
        <!-- Hero Section -->
        <section class="relative pt-16 pb-24 md:pt-24 md:pb-32 overflow-hidden">
            <!-- Ambient Background Glows -->
            <div class="absolute top-1/4 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[500px] h-[500px] bg-brand-blue/10 rounded-full blur-[120px] pointer-events-none"></div>
            
            <div class="max-w-7xl mx-auto px-6 text-center relative z-10">
                <!-- Mini Tagline -->
                <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-white/5 border border-white/10 text-xs font-semibold tracking-wider text-brand-blue uppercase mb-8 animate-fade-in">
                    <span class="w-1.5 h-1.5 rounded-full bg-brand-blue animate-pulse"></span>
                    For Minecraft 1.8.9 | Lunar, Forge and Vanilla.
                </div>

                <!-- Main Headlines -->
                <h1 class="font-heading font-extrabold text-5xl md:text-7xl lg:text-8xl tracking-tight leading-none text-white max-w-5xl mx-auto mb-6">
                    use haze client <br>
                    <span class="text-transparent bg-clip-text bg-gradient-to-r from-white via-brand-blue to-white">closet cheating</span>
                </h1>
                
                <p class="text-brand-gray text-lg md:text-xl max-w-2xl mx-auto font-light leading-relaxed mb-10">
                    Haze is an incredible 100% not skidded ghost client :3
                </p>

                <!-- CTA Buttons -->
                <div class="flex flex-col sm:flex-row items-center justify-center gap-4 mb-20">
                    <a href="#download" class="w-full sm:w-auto px-8 py-4 rounded-xl bg-brand-blue text-black font-heading font-bold tracking-wide hover:bg-white hover:scale-[1.02] transition-all duration-300 shadow-xl shadow-brand-blue/15 flex items-center justify-center gap-2">
                        Get Haze Client
                        <i data-lucide="download" class="w-5 h-5"></i>
                    </a>
                    <a href="#features" class="w-full sm:w-auto px-8 py-4 rounded-xl bg-white/5 text-white font-heading font-semibold border border-white/10 hover:bg-white/10 hover:border-white/20 transition-all duration-300 flex items-center justify-center gap-2">
                        Explore Features
                        <i data-lucide="chevron-down" class="w-5 h-5"></i>
                    </a>
                </div>

                <!-- Client Image Showcase (MIDDLE OF PAGE) -->
                <div class="relative max-w-5xl mx-auto rounded-2xl border border-white/10 p-2 bg-brand-dark/40 backdrop-blur-sm shadow-[0_0_50px_rgba(56,189,248,0.15)] group transition-all duration-500 hover:border-brand-blue/30">
                    <div class="absolute -inset-px rounded-2xl bg-gradient-to-tr from-brand-blue/20 via-transparent to-white/5 opacity-40 group-hover:opacity-100 transition-opacity duration-500 -z-10"></div>
                    <div class="overflow-hidden rounded-xl bg-brand-black">
                        <!-- Main Client Image Link provided in prompt -->
                        <img 
                            src="https://i.imgur.com/EX5PfRX.png" 
                            alt="Haze Client Interface" 
                            class="w-full h-auto object-cover transform scale-100 group-hover:scale-[1.01] transition-transform duration-700"
                            onerror="this.src='https://via.placeholder.com/1200x675/0d0d11/38bdf8?text=Haze+Client+Dashboard'; this.className='w-full h-auto min-h-[350px] flex items-center justify-center text-brand-gray bg-brand-dark'"
                        >
                    </div>
                </div>

            </div>
        </section>

        <!-- Features Showcase -->
        <section id="features" class="py-24 bg-brand-dark/40 border-t border-white/5 relative">
            <div class="max-w-7xl mx-auto px-6">
                
                <div class="text-center max-w-3xl mx-auto mb-16">
                    <h2 class="font-heading font-bold text-3xl md:text-4xl text-white mb-4">
                        made with my ass
                    </h2>
                    <p class="text-brand-gray text-base md:text-lg">
                        we dont care about you and we ratted this client 'obviously a joke.'
                    </p>
                </div>

                <!-- Features Grid -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <!-- Feature 1 -->
                    <div class="p-8 rounded-2xl bg-brand-black/50 border border-white/5 hover:border-brand-blue/20 transition-all duration-300">
                        <div class="w-12 h-12 rounded-xl bg-brand-blue/10 flex items-center justify-center text-brand-blue mb-6">
                            <i data-lucide="zap" class="w-6 h-6"></i>
                        </div>
                        <h3 class="font-heading font-semibold text-xl text-white mb-3">nice bypass</h3>
                        <p class="text-brand-gray text-sm leading-relaxed">
                            bypasses hypixel, intave, grim, polar and other anticheats.
                        </p>
                    </div>

                    <!-- Feature 2 -->
                    <div class="p-8 rounded-2xl bg-brand-black/50 border border-white/5 hover:border-brand-blue/20 transition-all duration-300">
                        <div class="w-12 h-12 rounded-xl bg-brand-blue/10 flex items-center justify-center text-brand-blue mb-6">
                            <i data-lucide="sliders" class="w-6 h-6"></i>
                        </div>
                        <h3 class="font-heading font-semibold text-xl text-white mb-3">extremely good modules</h3>
                        <p class="text-brand-gray text-sm leading-relaxed">
                            we have a lot of modules, with good bypass
                        </p>
                    </div>

                    <!-- Feature 3 -->
                    <div class="p-8 rounded-2xl bg-brand-black/50 border border-white/5 hover:border-brand-blue/20 transition-all duration-300">
                        <div class="w-12 h-12 rounded-xl bg-brand-blue/10 flex items-center justify-center text-brand-blue mb-6">
                            <i data-lucide="shield-check" class="w-6 h-6"></i>
                        </div>
                        <h3 class="font-heading font-semibold text-xl text-white mb-3">nice interface</h3>
                        <p class="text-brand-gray text-sm leading-relaxed">
                            nice UI, you can goon to it :3
                        </p>
                    </div>
                </div>

            </div>
        </section>

        <!-- Performance / Specifications Section -->
        <section id="performance" class="py-24 relative overflow-hidden">
            <div class="max-w-7xl mx-auto px-6">
                <div class="flex flex-col lg:flex-row items-center gap-16">
                    <div class="w-full lg:w-1/2">
                        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-brand-blue/10 text-brand-blue text-xs font-semibold mb-6">
                            ghost client haze
                        </div>
                        <h2 class="font-heading font-bold text-4xl md:text-5xl text-white tracking-tight mb-6">
                            zero shitty kids.<br>
                            hundred modules.
                        </h2>
                        <p class="text-brand-gray text-lg mb-8 leading-relaxed">
                            haze bypasses everything
                        </p>

                        <!-- Key Specs list -->
                        <div class="space-y-4">
                            <div class="flex items-start gap-4">
                                <div class="p-1 mt-1 rounded-full bg-brand-blue/10 text-brand-blue">
                                    <i data-lucide="check" class="w-4 h-4"></i>
                                </div>
                                <div>
                                    <h4 class="text-white font-semibold">ratted</h4>
                                    <p class="text-brand-gray text-sm">steals all your info.</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-4">
                                <div class="p-1 mt-1 rounded-full bg-brand-blue/10 text-brand-blue">
                                    <i data-lucide="check" class="w-4 h-4"></i>
                                </div>
                                <div>
                                    <h4 class="text-white font-semibold">no fuckng updates</h4>
                                    <p class="text-brand-gray text-sm">this client is updated once in 2 years.</p>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Performance stat boxes -->
                    <div class="w-full lg:w-1/2 grid grid-cols-2 gap-6">
                        <div class="p-8 rounded-2xl bg-brand-dark border border-white/5 flex flex-col justify-between">
                            <div class="text-brand-blue text-4xl font-heading font-extrabold mb-2">350+</div>
                            <div class="text-white font-medium text-sm mb-1">shitty files</div>
                            <p class="text-brand-gray text-xs">they are all ratted by the creator.</p>
                        </div>
                        <div class="p-8 rounded-2xl bg-brand-dark border border-white/5 flex flex-col justify-between">
                            <div class="text-brand-blue text-4xl font-heading font-extrabold mb-2">0.2s</div>
                            <div class="text-white font-medium text-sm mb-1">made for noobs</div>
                            <p class="text-brand-gray text-xs">made for noobs like you, that cant win a game.</p>
                        </div>
                        <div class="p-8 rounded-2xl bg-brand-dark border border-white/5 flex flex-col justify-between">
                            <div class="text-brand-blue text-4xl font-heading font-extrabold mb-2">100%</div>
                            <div class="text-white font-medium text-sm mb-1">goonable client</div>
                            <p class="text-brand-gray text-xs">nice client. 'white goes on the screen'<p
                        </div>
                        <div class="p-8 rounded-2xl bg-brand-dark border border-white/5 flex flex-col justify-between">
                            <div class="text-brand-blue text-4xl font-heading font-extrabold mb-2">2x</div>
                            <div class="text-white font-medium text-sm mb-1">Faster Load Times</div>
                            <p class="text-brand-gray text-xs">Optimized directory assets skip redundant sequences.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Download & CTA Section -->
        <section id="download" class="py-24 bg-gradient-to-b from-brand-black to-brand-dark border-t border-white/5 relative">
            <div class="absolute inset-0 bg-[radial-gradient(ellipse_at_bottom,rgba(56,189,248,0.08),transparent_50%)] pointer-events-none"></div>
            <div class="max-w-4xl mx-auto px-6 text-center relative z-10">
                <img src="https://i.imgur.com/MqJYETN.png" alt="Haze Logo" class="h-16 w-auto mx-auto mb-8 object-contain" onerror="this.style.display='none'">
                
                <h2 class="font-heading font-bold text-4xl md:text-5xl text-white mb-6 tracking-tight">
                    if you are noob, use haze client today
                </h2>
                <p class="text-brand-gray text-base md:text-lg max-w-xl mx-auto mb-10">
                    install haze, and get ratted xd, just kidding, its safe.
                </p>

                <!-- Download Grid options -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 max-w-2xl mx-auto">
                    <button class="flex items-center justify-center gap-3 p-4 rounded-xl bg-white text-black font-semibold hover:bg-brand-blue transition-colors duration-300">
                        <i data-lucide="monitor" class="w-5 h-5"></i>
                        <span>Windows</span>
                    </button>
                    <button class="flex items-center justify-center gap-3 p-4 rounded-xl bg-white/5 text-white border border-white/10 hover:border-brand-blue hover:text-brand-blue transition-all duration-300">
                        <i data-lucide="apple" class="w-5 h-5"></i>
                        <span>macOS</span>
                    </button>
                    <button class="flex items-center justify-center gap-3 p-4 rounded-xl bg-white/5 text-white border border-white/10 hover:border-brand-blue hover:text-brand-blue transition-all duration-300">
                        <i data-lucide="terminal" class="w-5 h-5"></i>
                        <span>Linux</span>
                    </button>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="border-t border-white/5 py-12 bg-brand-black">
        <div class="max-w-7xl mx-auto px-6 flex flex-col sm:flex-row items-center justify-between gap-6">
            <!-- Brand Info -->
            <div class="flex items-center gap-3">
                <img src="https://i.imgur.com/MqJYETN.png" alt="Haze Logo" class="h-6 w-auto object-contain" onerror="this.style.display='none'">
                <span class="font-heading font-bold text-sm tracking-widest text-white">HAZE CLIENT</span>
            </div>
            
            <!-- Legal / Info standard links -->
            <div class="flex gap-8 text-xs text-brand-gray">
                <span>Not affiliated with Mojang Studios or Microsoft.</span>
                <a href="#" class="hover:text-brand-blue transition-colors">Privacy Policy</a>
                <a href="#" class="hover:text-brand-blue transition-colors">Terms of Service</a>
            </div>

            <!-- Copyright -->
            <div class="text-xs text-brand-gray/60">
                &copy; 2026 Haze Client. All rights reserved.
            </div>
        </div>
    </footer>

    <!-- Lucide Icons Initialization & Navigation Script -->
    <script>
        // Initialize simple icons
        lucide.createIcons();

        // Simple Mobile Menu Toggle
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');

        mobileMenuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Auto-close menu when standard links are clicked
        const mobileLinks = mobileMenu.querySelectorAll('a');
        mobileLinks.forEach(link => {
            link.addEventListener('click', () => {
                mobileMenu.classList.add('hidden');
            });
        });
    </script>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Professional Portfolio - Muskan Varshney</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Use Inter font family -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
        }
        /* Custom styles for mobile menu toggle visibility */
        .hidden-until-lg {
            display: none;
        }
        @media (min-width: 1024px) {
            .hidden-until-lg {
                display: flex;
            }
        }
    </style>
</head>
<body class="bg-gray-900 text-gray-200 antialiased">

    <!-- Mobile Menu State Toggle Script -->
    <script>
        function toggleMenu() {
            const menu = document.getElementById('mobile-menu');
            menu.classList.toggle('hidden');
        }

        // Function to handle contact form submission (front-end simulation)
        function handleContactSubmit(event) {
            event.preventDefault();
            const form = event.target;
            const name = form.name.value;
            const email = form.email.value;
            const message = form.message.value;

            // Log data (simulating sending to a backend)
            console.log('--- Form Submission Data ---');
            console.log('Name:', name);
            console.log('Email:', email);
            console.log('Message:', message);
            console.log('----------------------------');

            // Show a custom success message
            const statusMessage = document.getElementById('form-status');
            statusMessage.textContent = `Thank you, ${name}! Your message has been received (simulated).`;
            statusMessage.classList.remove('hidden');
            statusMessage.classList.add('bg-teal-500');
            form.reset();

            // Hide message after 5 seconds
            setTimeout(() => {
                statusMessage.classList.add('hidden');
                statusMessage.classList.remove('bg-teal-500');
            }, 5000);
        }
    </script>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-50 bg-gray-900/95 backdrop-blur-sm shadow-lg">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <!-- Logo/Name (Changed from J.D. to M.V.) -->
                <a href="#hero" class="text-2xl font-bold text-teal-400 hover:text-teal-300 transition duration-300">
                    M.V.
                </a>
                
                <!-- Desktop Navigation Links -->
                <nav class="hidden-until-lg space-x-8">
                    <a href="#hero" class="text-gray-300 hover:text-teal-400 px-3 py-2 rounded-md text-sm font-medium transition duration-200">Home</a>
                    <a href="#about" class="text-gray-300 hover:text-teal-400 px-3 py-2 rounded-md text-sm font-medium transition duration-200">About</a>
                    <a href="#projects" class="text-gray-300 hover:text-teal-400 px-3 py-2 rounded-md text-sm font-medium transition duration-200">Projects</a>
                    <a href="#contact" class="text-gray-300 hover:text-teal-400 px-3 py-2 rounded-md text-sm font-medium transition duration-200">Contact</a>
                </nav>

                <!-- Mobile Menu Button -->
                <button type="button" onclick="toggleMenu()" class="lg:hidden p-2 rounded-md text-gray-400 hover:text-white hover:bg-gray-800 focus:outline-none focus:ring-2 focus:ring-inset focus:ring-teal-500" aria-controls="mobile-menu" aria-expanded="false">
                    <svg class="h-6 w-6" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7" />
                    </svg>
                </button>
            </div>
        </div>

        <!-- Mobile Menu (Hidden by default) -->
        <div class="hidden lg:hidden" id="mobile-menu">
            <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3 flex flex-col">
                <a href="#hero" onclick="toggleMenu()" class="text-gray-300 hover:bg-gray-800 hover:text-white block px-3 py-2 rounded-md text-base font-medium">Home</a>
                <a href="#about" onclick="toggleMenu()" class="text-gray-300 hover:bg-gray-800 hover:text-white block px-3 py-2 rounded-md text-base font-medium">About</a>
                <a href="#projects" onclick="toggleMenu()" class="text-gray-300 hover:bg-gray-800 hover:text-white block px-3 py-2 rounded-md text-base font-medium">Projects</a>
                <a href="#contact" onclick="toggleMenu()" class="text-gray-300 hover:bg-gray-800 hover:text-white block px-3 py-2 rounded-md text-base font-medium">Contact</a>
            </div>
        </div>
    </header>

    <main>
        <!-- Hero Section -->
        <section id="hero" class="min-h-[calc(100vh-64px)] flex items-center justify-center pt-16 pb-12">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
                <h1 class="text-4xl sm:text-6xl lg:text-7xl font-extrabold tracking-tight mb-4">
                    Hi, I'm <span class="text-teal-400">Muskan Varshney</span>
                </h1>
                <p class="mt-3 text-xl sm:text-2xl text-gray-400 max-w-3xl mx-auto">
                    A Full Stack Developer passionate about building accessible and impactful web applications.
                </p>
                <div class="mt-8 flex justify-center space-x-4">
                    <a href="#projects" class="inline-flex items-center justify-center px-6 py-3 border border-transparent text-base font-medium rounded-lg shadow-sm text-gray-900 bg-teal-400 hover:bg-teal-300 transition duration-300 transform hover:scale-105">
                        View Projects
                    </a>
                    <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 border border-teal-400 text-base font-medium rounded-lg shadow-sm text-teal-400 hover:bg-teal-400 hover:text-gray-900 transition duration-300 transform hover:scale-105">
                        Get In Touch
                    </a>
                </div>
            </div>
        </section>

        <!-- About Me Section -->
        <div class="border-t border-gray-800"></div>
        <section id="about" class="py-16 sm:py-24">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-3xl font-extrabold text-white text-center mb-12">
                    About Me
                </h2>
                <div class="grid md:grid-cols-2 gap-12 items-center">
                    <div class="space-y-6">
                        <p class="text-lg text-gray-400">
                            I am a seasoned developer with 5+ years of experience specializing in the **MERN stack** (MongoDB, Express, React, Node.js). My focus is on creating scalable, high-performance applications that deliver exceptional user experiences.
                        </p>
                        <p class="text-lg text-gray-400">
                            Beyond coding, I'm dedicated to clean architecture, automated testing, and continuous learning. I thrive in collaborative environments and enjoy translating complex problems into elegant, simple solutions.
                        </p>
                        <p class="text-lg text-gray-400">
                            When I'm not writing code, you can find me hiking or contributing to open-source projects.
                        </p>
                    </div>
                    <div class="p-6 bg-gray-800 rounded-xl shadow-2xl">
                        <h3 class="text-xl font-bold text-teal-400 mb-4">My Core Skills</h3>
                        <div class="flex flex-wrap gap-3">
                            <span class="px-3 py-1 bg-teal-600/30 text-teal-300 rounded-full text-sm font-medium">React & Next.js</span>
                            <span class="px-3 py-1 bg-teal-600/30 text-teal-300 rounded-full text-sm font-medium">Node.js & Express</span>
                            <span class="px-3 py-1 bg-teal-600/30 text-teal-300 rounded-full text-sm font-medium">TypeScript</span>
                            <span class="px-3 py-1 bg-teal-600/30 text-teal-300 rounded-full text-sm font-medium">Tailwind CSS</span>
                            <span class="px-3 py-1 bg-teal-600/30 text-teal-300 rounded-full text-sm font-medium">MongoDB & SQL</span>
                            <span class="px-3 py-1 bg-teal-600/30 text-teal-300 rounded-full text-sm font-medium">AWS / Azure</span>
                            <span class="px-3 py-1 bg-teal-600/30 text-teal-300 rounded-full text-sm font-medium">CI/CD & DevOps</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Projects Section -->
        <div class="border-t border-gray-800"></div>
        <section id="projects" class="py-16 sm:py-24 bg-gray-850">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-3xl font-extrabold text-white text-center mb-12">
                    Featured Projects
                </h2>
                <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">

                    <!-- Project Card 1 -->
                    <div class="bg-gray-800 p-6 rounded-xl shadow-xl border border-gray-700 hover:border-teal-400 transition duration-300 transform hover:scale-[1.02]">
                        <h3 class="text-xl font-bold text-teal-400 mb-2">E-commerce Platform</h3>
                        <p class="text-gray-400 mb-4 text-sm">A scalable headless e-commerce solution built with Next.js and Stripe.</p>
                        <ul class="flex flex-wrap gap-2 mb-4">
                            <li class="px-2 py-0.5 text-xs bg-gray-700 rounded text-gray-300">Next.js</li>
                            <li class="px-2 py-0.5 text-xs bg-gray-700 rounded text-gray-300">TypeScript</li>
                            
                        </ul>
                        <a href="#" class="text-sm font-medium text-teal-400 hover:text-teal-300">View Details &rarr;</a>
                    </div>

                    <!-- Project Card 2 -->
                    <div class="bg-gray-800 p-6 rounded-xl shadow-xl border border-gray-700 hover:border-teal-400 transition duration-300 transform hover:scale-[1.02]">
                        <h3 class="text-xl font-bold text-teal-400 mb-2">Real-Time Chat App</h3>
                        <p class="text-gray-400 mb-4 text-sm">A collaborative chat application featuring websockets and end-to-end encryption.</p>
                        <ul class="flex flex-wrap gap-2 mb-4">
                            <li class="px-2 py-0.5 text-xs bg-gray-700 rounded text-gray-300">React</li>
                
                            <li class="px-2 py-0.5 text-xs bg-gray-700 rounded text-gray-300">Node.js</li>
                        </ul>
                        <a href="#" class="text-sm font-medium text-teal-400 hover:text-teal-300">View Details &rarr;</a>
                    </div>

                    <!-- Project Card 3 -->
                    <div class="bg-gray-800 p-6 rounded-xl shadow-xl border border-gray-700 hover:border-teal-400 transition duration-300 transform hover:scale-[1.02]">
                        <h3 class="text-xl font-bold text-teal-400 mb-2">DevOps Dashboard</h3>
                        <p class="text-gray-400 mb-4 text-sm">A custom dashboard for monitoring CI/CD pipelines and infrastructure health.</p>
                        <ul class="flex flex-wrap gap-2 mb-4">
                            <li class="px-2 py-0.5 text-xs bg-gray-700 rounded text-gray-300">Vue.js</li>
                            <li class="px-2 py-0.5 text-xs bg-gray-700 rounded text-gray-300">Kubernetes API</li>
                            
                        </ul>
                        <a href="#" class="text-sm font-medium text-teal-400 hover:text-teal-300">View Details &rarr;</a>
                    </div>

                </div>
            </div>
        </section>

        <!-- Contact Section -->
        <div class="border-t border-gray-800"></div>
        <section id="contact" class="py-16 sm:py-24">
            <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-3xl font-extrabold text-white text-center mb-12">
                    Let's Connect
                </h2>
                <div class="bg-gray-800 p-8 sm:p-10 rounded-xl shadow-2xl">
                    <p class="text-gray-400 mb-6 text-center">
                        Have a project idea or a question? Send me a message, and I'll get back to you soon.
                    </p>

                    <!-- Form Status Message -->
                    <div id="form-status" class="hidden p-4 mb-4 text-sm text-gray-900 rounded-lg" role="alert"></div>
                    
                    <form onsubmit="handleContactSubmit(event)">
                        <!-- Name Field -->
                        <div class="mb-6">
                            <label for="name" class="block text-sm font-medium text-gray-300 mb-2">Name</label>
                            <input type="text" id="name" name="name" required 
                                class="w-full px-4 py-3 bg-gray-900 border border-gray-700 rounded-lg focus:ring-teal-500 focus:border-teal-500 text-white placeholder-gray-500 transition duration-200" 
                                placeholder="Your Name">
                        </div>
                        
                        <!-- Email Field -->
                        <div class="mb-6">
                            <label for="email" class="block text-sm font-medium text-gray-300 mb-2">Email</label>
                            <input type="email" id="email" name="email" required 
                                class="w-full px-4 py-3 bg-gray-900 border border-gray-700 rounded-lg focus:ring-teal-500 focus:border-teal-500 text-white placeholder-gray-500 transition duration-200" 
                                placeholder="name@example.com">
                        </div>

                        <!-- Message Field -->
                        <div class="mb-6">
                            <label for="message" class="block text-sm font-medium text-gray-300 mb-2">Message</label>
                            <textarea id="message" name="message" rows="5" required 
                                class="w-full px-4 py-3 bg-gray-900 border border-gray-700 rounded-lg focus:ring-teal-500 focus:border-teal-500 text-white placeholder-gray-500 transition duration-200" 
                                placeholder="Your detailed message..."></textarea>
                        </div>

                        <!-- Submit Button -->
                        <button type="submit" class="w-full flex justify-center items-center px-6 py-3 border border-transparent text-base font-medium rounded-lg shadow-sm text-gray-900 bg-teal-400 hover:bg-teal-300 transition duration-300 transform hover:scale-[1.01] focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-offset-gray-900 focus:ring-teal-500">
                            Send Message
                        </button>
                        <p class="text-xs text-gray-500 mt-3 text-center">
                            *Note: This form submission is simulated on the front-end (data is logged to console). A backend service is required for actual email delivery.
                        </p>
                    </form>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 border-t border-gray-800 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center text-sm text-gray-500">
            &copy; 2025 Muskan Varshney. All rights reserved. | Built with Tailwind CSS.
        </div>
    </footer>

</body>
</html>

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WKT Academia - Treinamento de Alto Nível</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Oswald:wght@400;700&family=Roboto:wght@300;400;700&display=swap');
        
        body {
            font-family: 'Roboto', sans-serif;
        }
        
        .logo-text {
            font-family: 'Oswald', sans-serif;
            color: #e53e3e;
        }
        
        .punch-logo {
            position: relative;
            width: 40px;
            height: 40px;
        }
        
        .punch-logo::before {
            content: "";
            position: absolute;
            width: 30px;
            height: 30px;
            background-color: #e53e3e;
            border-radius: 50%;
            top: 5px;
            left: 5px;
        }
        
        .punch-logo::after {
            content: "";
            position: absolute;
            width: 20px;
            height: 8px;
            background-color: #fff;
            border-radius: 4px;
            transform: rotate(-45deg);
            top: 16px;
            left: 10px;
        }
        
        .plan-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        
        .hero-section {
            background: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)), url(https://i.imgur.com/OjbQEnr.png);
            background-size: cover;
            background-position: center;
        }
        
        .feature-icon {
            font-size: 2.5rem;
            color: #e53e3e;
        }
    </style>
</head>
<body class="bg-gray-100">
    <!-- Header/Navbar -->
    <header class="bg-white shadow-md sticky top-0 z-50">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <img src="https://sdmntprsouthcentralus.oaiusercontent.com/files/00000000-4764-61f7-9528-26bda42ae697/raw?se=2025-04-30T23%3A30%3A19Z&sp=r&sv=2024-08-04&sr=b&scid=e17d1dbe-6ac6-5dd5-b48c-b4a1332e2cfa&skoid=cbbaa726-4a2e-4147-932c-56e6e553f073&sktid=a48cca56-e6da-484e-a814-9c849652bcb3&skt=2025-04-30T04%3A49%3A39Z&ske=2025-05-01T04%3A49%3A39Z&sks=b&skv=2024-08-04&sig=wirDWGHsuYemnwXCL84eDasE7sSSqP5XbfHR8/lPqII%3D" alt="Logo WKT" class="h-12 w-auto">
                <h1 class="logo-text text-3xl font-bold">WKT</h1>
            </div>
        </div>
    </header>
    
            
            <nav class="hidden md:flex space-x-8">
                <a href="#home" class="text-gray-800 hover:text-red-600 font-medium">Início</a>
                <a href="#about" class="text-gray-800 hover:text-red-600 font-medium">Sobre</a>
                <a href="#plans" class="text-gray-800 hover:text-red-600 font-medium">Planos</a>
                <a href="#contact" class="text-gray-800 hover:text-red-600 font-medium">Contato</a>
            </nav>
            
            <button class="md:hidden text-gray-800">
                <i class="fas fa-bars text-2xl"></i>
            </button>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero-section text-white py-20 md:py-32">
        <div class="container mx-auto px-4 text-center">
            <h1 class="text-4xl md:text-6xl font-bold mb-6">TRANSFORME SEU CORPO NA <span class="logo-text">WKT</span></h1>
            <p class="text-xl md:text-2xl mb-8 max-w-3xl mx-auto">Descubra seu potencial com nossos treinamentos especializados e alcance resultados extraordinários.</p>
            <a href="#plans" class="bg-red-600 hover:bg-red-700 text-white font-bold py-3 px-8 rounded-full text-lg transition duration-300 inline-block">CONHEÇA NOSSOS PLANOS</a>
        </div>
    </section>

    <!-- Features Section -->
    <section class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center mb-12">POR QUE TREINAR NA <span class="logo-text">WKT</span>?</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="text-center px-6">
                    <div class="feature-icon mb-4">
                        <i class="fas fa-dumbbell"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Equipamentos Modernos</h3>
                    <p class="text-gray-600">Academia equipada com os melhores aparelhos do mercado para garantir seu melhor desempenho.</p>
                </div>
                
                <div class="text-center px-6">
                    <div class="feature-icon mb-4">
                        <i class="fas fa-user-tie"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Professores Qualificados</h3>
                    <p class="text-gray-600">Nossa equipe é formada por profissionais altamente capacitados e com vasta experiência.</p>
                </div>
                
                <div class="text-center px-6">
                    <div class="feature-icon mb-4">
                        <i class="fas fa-heartbeat"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Resultados Comprovados</h3>
                    <p class="text-gray-600">Metodologia testada e aprovada por centenas de alunos que alcançaram seus objetivos, atletas de Jiu-Jitsu Campeões,melhoras em condicionamentos fisicos e muito mais.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Plans Section -->
    <section id="plans" class="py-16 bg-gray-100">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center mb-4">NOSSOS <span class="logo-text">PLANOS</span></h2>
            <p class="text-center text-gray-600 mb-12 max-w-2xl mx-auto">Escolha o plano que melhor se adapta aos seus objetivos e comece sua transformação hoje mesmo.</p>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Jiu-Jitsu Plan -->
                <div class="bg-white rounded-lg overflow-hidden shadow-lg plan-card transition duration-300">
                    <div class="bg-red-600 py-4 px-6">
                        <h3 class="text-white text-2xl font-bold">plano semestral</h3>
                    </div>
                    <div class="p-6">
                        <div class="text-4xl font-bold mb-4">6x  R$ 399,00<span class="text-lg text-gray-500">/mês</span></div>
                        <ul class="mb-6 space-y-3">
                            <li class="flex items-center">
                                <i class="fas fa-check text-green-500 mr-2"></i>
                                <span>Aulas 3x na semana</span>
                            </li>
                            <li class="flex items-center">
                                <i class="fas fa-check text-green-500 mr-2"></i>
                                <span>acompanhamento de profissionais</span>
                            </li>
                            <li class="flex items-center">
                                <i class="fas fa-check text-green-500 mr-2"></i>
                                <span>Treinos específicos</span>
                            </li>
                           
                        </ul>
                        <a href="#matricula-form" class="block w-full text-center bg-black hover:bg-gray-800 text-white font-bold py-3 px-4 rounded transition duration-300">MATRICULE-SE</a>

                    </div>
                </div>
                
                <!-- Athlete Preparation Plan -->
                <div class="bg-white rounded-lg overflow-hidden shadow-lg plan-card transition duration-300 transform scale-105">
                    <div class="bg-black py-4 px-6">
                        <h3 class="text-white text-2xl font-bold">plano anual</h3>
                        <div class="text-red-400 text-sm font-medium">PLANO MAIS POPULAR</div>
                    </div>
                    <div class="p-6">
                        <div class="text-4xl font-bold mb-4">12x    R$ 379,00<span class="text-lg text-gray-500">/mês</span></div>
                        <ul class="mb-6 space-y-3">
                            <li class="flex items-center">
                                <i class="fas fa-check text-green-500 mr-2"></i>
                                <span>Avaliação física completa</span>
                            </li>
                            <li class="flex items-center">
                                <i class="fas fa-check text-green-500 mr-2"></i>
                                <span>Treino personalizado</span>
                            </li>
                            <li class="flex items-center">
                                <i class="fas fa-check text-green-500 mr-2"></i>
                                <span>+ sabados extras</span>
                            </li>
                           
                        </ul>
                        <a href="#matricula-form" class="block w-full text-center bg-black hover:bg-gray-800 text-white font-bold py-3 px-4 rounded transition duration-300">MATRICULE-SE</a>

                    </div>
                </div>
                <!-- Bodybuilding Plan -->
                <div class="bg-white rounded-lg overflow-hidden shadow-lg plan-card transition duration-300">
                    <div class="bg-red-600 py-4 px-6">
                        <h3 class="text-white text-2xl font-bold">Jiu-Jitsu</h3>
                    </div>
                    <div class="p-6">
                        <div class="text-4xl font-bold mb-4">R$ 200<span class="text-lg text-gray-500">/mês</span></div>
                        <ul class="mb-6 space-y-3">
                            <li class="flex items-center">
                                <i class="fas fa-check text-green-500 mr-2"></i>
                                <span>Acesso ilimitado</span>
                            </li>
                            <li class="flex items-center">
                                <i class="fas fa-check text-green-500 mr-2"></i>
                                <span>diversos faixas pretas nomeados</span>
                            </li>
                            <li class="flex items-center">
                                <i class="fas fa-check text-green-500 mr-2"></i>
                                <span>diversos horarios</span>
                            </li>
                        </ul>
                        <a href="#matricula-form" class="block w-full text-center bg-black hover:bg-gray-800 text-white font-bold py-3 px-4 rounded transition duration-300">MATRICULE-SE</a>

                    </div>
                </div>
                      

                        
                
    </section>

    <!-- About Section -->
    <section id="about" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <div class="flex flex-col md:flex-row items-center">
                <div class="md:w-1/2 mb-8 md:mb-0 md:pr-8">
                    <img src="https://i.imgur.com/8PnBFSV.jpeg">
                </div>
                <div class="md:w-1/2">
                    <h2 class="text-3xl font-bold mb-6">SOBRE A <span class="logo-text">WKT</span></h2>
                    <p class="text-gray-600 mb-4">Fundada em 2010, a WKT surgiu com o propósito de revolucionar o treinamento físico, combinando técnicas avançadas com metodologias comprovadas para oferecer os melhores resultados aos nossos alunos.</p>
                    <p class="text-gray-600 mb-6">Nossa filosofia é baseada em três pilares: excelência técnica, comprometimento com resultados e formação de atletas completos, tanto fisicamente quanto mentalmente.</p>
                    
                    <div class="grid grid-cols-2 gap-4 mb-6">
                        <div class="bg-gray-100 p-4 rounded-lg">
                            <div class="text-red-600 font-bold text-2xl mb-2">10+</div>
                            <div class="text-gray-600">Anos de experiência</div>
                        </div>
                        <div class="bg-gray-100 p-4 rounded-lg">
                            <div class="text-red-600 font-bold text-2xl mb-2">500+</div>
                            <div class="text-gray-600">Alunos ativos</div>
                        </div>
                        <div class="bg-gray-100 p-4 rounded-lg">
                            <div class="text-red-600 font-bold text-2xl mb-2">50+</div>
                            <div class="text-gray-600">Campeões formados</div>
                        </div>
                        <div class="bg-gray-100 p-4 rounded-lg">
                            <div class="text-red-600 font-bold text-2xl mb-2">temos</div>
                            <div class="text-gray-600">Campeões mundiais de diversas modalidades</div>
                        </div>
                    </div>
                    
                    <a href="#matricula-form" class="block w-full text-center bg-black hover:bg-gray-800 text-white font-bold py-3 px-4 rounded transition duration-300">agende uma aula experimental</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section class="py-16 bg-gray-100">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center mb-12">O QUE NOSSOS ALUNOS DIZEM</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="bg-white p-6 rounded-lg shadow">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 bg-red-600 rounded-full mr-4"></div>
                        <div>
                            <h4 class="font-bold">Nycolas Antunes</h4>
                            <div class="text-yellow-400">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">"sou competidor de Jiu-Jitsu e comecei meus treinos na wkt a uns 5 meses, desde entao meus resultados em campeonato melhoraram em um nivel absurdo, meu condicionamento fisico melhorou absurdamente e fiquei extremamente mais forte, recomendo demais!"</p>
                </div>
                
                <div class="bg-white p-6 rounded-lg shadow">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 bg-red-600 rounded-full mr-4"></div>
                        <div>
                            <h4 class="font-bold">Manoela sidney</h4>
                            <div class="text-yellow-400">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">"Comecei no Jiu-Jitsu sem nenhuma experiência e hoje já estou competindo. A metodologia da MKS é perfeita para quem quer evoluir rápido e com segurança."</p>
                </div>
                
                <div class="bg-white p-6 rounded-lg shadow">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 bg-red-600 rounded-full mr-4"></div>
                        <div>
                            <h4 class="font-bold">Igor weber</h4>
                            <div class="text-yellow-400">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star-half-alt"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">"A preparação física para atletas mudou completamente meu desempenho nos campeonatos. Em 6 meses já notei uma diferença enorme na minha resistência e força."</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <div class="max-w-4xl mx-auto">
                <h2 class="text-3xl font-bold text-center mb-12">FALE CONOSCO</h2>
                
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                    <div>
                        <h3 class="text-xl font-bold mb-4">INFORMAÇÕES DE CONTATO</h3>
                        
                        <div class="space-y-4">
                            <div class="flex items-start">
                                <div class="text-red-600 mr-4 mt-1">
                                    <i class="fas fa-map-marker-alt"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold">Endereço</h4>
                                    <p class="text-gray-600">Rua joaquim silveira, 405 - triangulo, Porto Alegre - RS</p>
                                    <p class="text-gray-600">CEP: 91060-320</p>
                                </div>
                            </div>
                            
                            <div class="flex items-start">
                                <div class="text-red-600 mr-4 mt-1">
                                    <i class="fas fa-phone-alt"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold">Telefone</h4>
                                    <p class="text-gray-600">(51) 3516-5167</p>
                                </div>
                            </div>
                            
                            <div class="flex items-start">
                                <div class="text-red-600 mr-4 mt-1">
                                    <i class="fas fa-envelope"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold">Email</h4>
                                    <p class="text-gray-600">Wktctpoa@gmail.com</p>
                                </div>
                            </div>
                            
                            <div class="flex items-start">
                                <div class="text-red-600 mr-4 mt-1">
                                    <i class="fas fa-clock"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold">Horário de Funcionamento</h4>
                                    <p class="text-gray-600">Segunda a Sexta: 6h às 21h<br>Sábado: 6h às 12h
                                </div>
                            </div>
                        </div>
                        
                        <div class="mt-8">
                            <h4 class="font-bold mb-4">NOS SIGA NAS REDES SOCIAIS</h4>
                            <div class="flex space-x-4">
                                <a href="https://www.facebook.com/WKT Centro de Treinamento Físico " target="_blank" class="bg-gray-200 hover:bg-red-600 hover:text-white w-10 h-10 rounded-full flex items-center justify-center transition duration-300">
                                    <i class="fab fa-facebook-f"></i>
                                </a>
                                <a href="https://www.instagram.com/wkt.oficial" target="_blank" class="bg-gray-200 hover:bg-red-600 hover:text-white w-10 h-10 rounded-full flex items-center justify-center transition duration-300">
                                    <i class="fab fa-instagram"></i>
                                </a>
                                
                                
                                <a href="https://wa.me/555135165167?text=Olá%2C%20gostaria%20de%20tirar%20algumas%20dúvidas%20sobre%20a%20WKT%2C%20poderia%20me%20ajudar%3F" target="_blank" class="bg-gray-200 hover:bg-green-500 hover:text-white w-10 h-10 rounded-full flex items-center justify-center transition duration-300">
                                    <i class="fab fa-whatsapp"></i>
                                </a>
                                
                                
                                
                            </div>
                        </div>
                    </div>
                    
                    <!-- Formulário -->
<div id="matricula-form">
    <form action="https://formsubmit.co/Wktctpoa@gmail.com" method="POST" class="space-y-4">
        <div>
            <label for="name" class="block text-gray-700 mb-1">Nome</label>
            <input type="text" name="name" id="name" class="w-full px-4 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-red-600">
        </div>
        <div>
            <label for="email" class="block text-gray-700 mb-1">Email</label>
            <input type="email" name="email" id="email" class="w-full px-4 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-red-600">
        </div>
        <div>
            <label for="phone" class="block text-gray-700 mb-1">Telefone</label>
            <input type="tel" name="phone" id="phone" class="w-full px-4 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-red-600">
        </div>
        <div>
            <label for="message" class="block text-gray-700 mb-1">Mensagem</label>
            <textarea name="message" id="message" rows="4" class="w-full px-4 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-red-600"></textarea>
        </div>
        <button type="submit" class="bg-red-600 hover:bg-red-700 text-white font-bold py-3 px-6 rounded transition duration-300 w-full">ENVIAR MENSAGEM</button>
    </form>
</div>


    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-8">
        <div class="container mx-auto px-4">
            <div class="flex flex-col md:flex-row justify-between items-center">
                <div class="flex items-center space-x-2 mb-4 md:mb-0">
                    <div class="punch-logo"></div>
                    <h1 class="logo-text text-2xl font-bold">WKT</h1>
                </div>
                
                <div class="text-center md:text-right">
                    <p class="text-gray-400">© 2023 WKT Academia. Todos os direitos reservados.</p>
                    <p class="text-gray-400">Desenvolvido com <i class="fas fa-heart text-red-600"></i> para atletas de verdade</p>
                </div>
            </div>
        </div>
    </footer>

    <script>
        // Simple JavaScript for mobile menu toggle
        document.addEventListener('DOMContentLoaded', function() {
            const mobileMenuButton = document.querySelector('.md\\:hidden');
            const navLinks = document.querySelector('nav');
            
            mobileMenuButton.addEventListener('click', function() {
                navLinks.classList.toggle('hidden');
                navLinks.classList.toggle('flex');
                navLinks.classList.toggle('flex-col');
                navLinks.classList.toggle('absolute');
                navLinks.classList.toggle('top-16');
                navLinks.classList.toggle('left-0');
                navLinks.classList.toggle('right-0');
                navLinks.classList.toggle('bg-white');
                navLinks.classList.toggle('p-4');
                navLinks.classList.toggle('shadow-md');
                navLinks.classList.toggle('space-y-4');
                navLinks.classList.toggle('space-x-8');
            });
            
            // Smooth scrolling for anchor links
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function (e) {
                    e.preventDefault();
                    
                    document.querySelector(this.getAttribute('href')).scrollIntoView({
                        behavior: 'smooth'
                    });
                    
                    // Close mobile menu if open
                    if (!navLinks.classList.contains('hidden')) {
                        mobileMenuButton.click();
                    }
                });
            });
        });
    </script>
</body>
</html>
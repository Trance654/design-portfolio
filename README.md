<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>创意设计师 - 个人作品集官网</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdn.jsdelivr.net/npm/font-awesome@4.7.0/css/font-awesome.min.css" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#ff5a5a',
                        lightRed: '#ffe9e9',
                    },
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                    },
                }
            }
        }
    </script>
    <style type="text/tailwindcss">
        @layer utilities {
            .text-shadow-sm { text-shadow: 0 1px 2px rgba(0,0,0,0.1); }
            .bg-blob {
                background: radial-gradient(circle at center, #ff5a5a 0%, transparent 70%);
                opacity: 0.12;
            }
            .red-line {
                background-image: url("data:image/svg+xml,%3Csvg width='200' height='30' viewBox='0 0 200 30' fill='none' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M0 15C50 -5, 150 35, 200 15' stroke='%23ff5a5a' stroke-width='1.5' fill='none' stroke-dasharray='3 3'/%3E%3C/svg%3E");
                background-repeat: no-repeat;
                background-position: center;
            }
        }
    </style>
</head>
<body class="bg-white text-gray-900 overflow-x-hidden">
    <!-- 导航栏 -->
    <nav class="w-full py-4 px-6 md:px-16 flex justify-between items-center relative z-20">
        <div class="font-bold text-xl tracking-tight">张明｜创意设计师</div>
        <div class="hidden md:flex gap-6 text-sm font-medium">
            <a href="#about" class="hover:text-primary transition-colors">关于我</a>
            <a href="#services" class="hover:text-primary transition-colors">服务项目</a>
            <a href="#brand" class="hover:text-primary transition-colors">合作平台</a>
            <a href="#portfolio" class="hover:text-primary transition-colors">作品集</a>
            <a href="#contact" class="hover:text-primary transition-colors">联系方式</a>
        </div>
        <button class="bg-black text-white px-4 py-2 text-xs font-medium hover:bg-primary transition-colors">作品集首页</button>
        <i class="fa fa-bars md:hidden text-xl"></i>
    </nav>

    <!-- Hero 首页首屏区块 -->
    <section class="relative min-h-[85vh] w-full flex flex-col md:flex-row items-center justify-between px-6 md:px-16 py-8">
        <!-- 淡红色流体装饰背景 -->
        <div class="absolute top-0 right-0 w-[600px] h-[600px] bg-blob rounded-full -z-10 translate-x-1/3 -translate-y-1/4"></div>
        <div class="absolute top-10 left-10 opacity-5 text-[120px] font-bold text-gray-400 -z-10">Design</div>

        <!-- 左侧文字介绍 -->
        <div class="md:w-1/2 space-y-6">
            <p class="text-sm text-gray-500">你好，我是</p>
            <h2 class="text-xl font-medium">张明</h2>
            <h1 class="text-[clamp(2.5rem,6vw,4rem)] font-bold leading-tight">创意设计师.</h1>
            <p class="text-gray-600 max-w-md text-sm leading-relaxed">
                专注视觉创意设计，擅长结合创意视觉与商业传播，为品牌打造独特且有记忆点的视觉解决方案。
            </p>
            <!-- 社交平台图标 -->
            <div class="flex gap-4 text-gray-700">
                <i class="fa fa-weibo"></i>
                <i class="fa fa-wechat"></i>
                <i class="fa fa-dribbble"></i>
                <i class="fa fa-linkedin"></i>
            </div>
            <button class="bg-primary text-white px-6 py-3 text-sm font-medium hover:bg-red-600 transition-colors w-fit">下载简历</button>
        </div>

        <!-- 右侧人像区域 -->
        <div class="md:w-1/2 mt-10 md:mt-0 relative">
            <div class="w-[320px] h-[380px] bg-primary/20 rounded-full absolute -z-10 right-8 top-4"></div>
            <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=400&auto=format&fit=crop" alt="设计师人像" class="w-[300px] h-auto object-cover relative z-10">
            <!-- 红色虚线曲线装饰 -->
            <div class="absolute left-0 bottom-0 w-full h-full red-line opacity-70 -z-20"></div>
        </div>
    </section>

    <!-- About Me 关于我 -->
    <section id="about" class="w-full px-6 md:px-16 py-20 relative">
        <div class="absolute left-8 top-20 flex flex-col gap-2">
            <span class="w-2 h-2 rounded-full bg-primary"></span>
            <span class="w-2 h-2 rounded-full bg-primary/60"></span>
            <span class="w-2 h-2 rounded-full bg-primary/30"></span>
        </div>
        <div class="max-w-5xl mx-auto text-center mb-16">
            <h2 class="text-3xl font-bold mb-4">关于我.</h2>
            <p class="text-gray-600 text-sm max-w-2xl mx-auto">
                我是一名全栈视觉设计师，深耕网页设计、平面视觉、用户体验领域。擅长挖掘品牌核心调性，结合用户习惯打造兼具美感与实用性的设计作品，拥有多年品牌全案落地经验。
            </p>
        </div>
        <div class="flex justify-center">
            <div class="relative">
                <div class="w-[380px] h-[420px] bg-gray-100 rotate-6 absolute -z-10"></div>
                <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=450&auto=format&fit=crop" alt="个人形象照" class="w-[360px] h-auto relative z-10">
                <!-- 虚线圆环装饰 -->
                <div class="absolute inset-0 border border-dashed border-primary/60 rounded-full scale-110"></div>
                <span class="absolute right-0 bottom-12 w-3 h-3 rounded-full bg-primary"></span>
            </div>
        </div>
    </section>

    <!-- Services 服务项目 -->
    <section id="services" class="w-full px-6 md:px-16 py-20 bg-white">
        <div class="text-center mb-16">
            <h2 class="text-3xl font-bold mb-4">服务项目.</h2>
            <p class="text-gray-600 text-sm max-w-2xl mx-auto">
                团队具备完整设计产业链服务能力，涵盖界面设计、视觉网页、品牌开发、插画、VI视觉全套设计服务。
            </p>
        </div>
        <div class="grid md:grid-cols-3 gap-8 max-w-5xl mx-auto">
            <!-- UI/UX 设计卡片 -->
            <div class="p-6 hover:shadow-lg transition-shadow rounded-md">
                <div class="w-12 h-12 bg-primary/10 flex items-center justify-center mb-4">
                    <i class="fa fa-paint-brush text-primary text-xl"></i>
                </div>
                <h3 class="font-bold mb-2">UI/UX 界面设计</h3>
                <p class="text-sm text-gray-500">移动端APP、小程序、后台管理系统界面设计，以用户体验为核心，兼顾交互流畅与视觉美观。</p>
            </div>
            <!-- 网页设计卡片 -->
            <div class="p-6 hover:shadow-lg transition-shadow rounded-md">
                <div class="w-12 h-12 bg-primary/10 flex items-center justify-center mb-4">
                    <i class="fa fa-desktop text-primary text-xl"></i>
                </div>
                <h3 class="font-bold mb-2">品牌网页设计</h3>
                <p class="text-sm text-gray-500">企业官网、个人作品集、活动专题页定制，适配电脑与移动端，提升品牌线上形象。</p>
            </div>
            <!-- 网站开发卡片 -->
            <div class="p-6 hover:shadow-lg transition-shadow rounded-md">
                <div class="w-12 h-12 bg-primary/10 flex items-center justify-center mb-4">
                    <i class="fa fa-code text-primary text-xl"></i>
                </div>
                <h3 class="font-bold mb-2">WordPress 建站开发</h3>
                <p class="text-sm text-gray-500">基于WP搭建可自主管理网站，模板定制、功能插件开发、后期维护一站式服务。</p>
            </div>
        </div>
    </section>

    <!-- Contributors 合作平台 -->
    <section id="brand" class="w-full px-6 md:px-16 py-16 bg-gray-50">
        <div class="text-center mb-12">
            <h2 class="text-3xl font-bold mb-4">合作平台.</h2>
            <p class="text-gray-600 text-sm max-w-2xl mx-auto">
                长期入驻全球主流设计平台，依托平台资源简化设计对接流程，高效对接各类品牌客户需求。
            </p>
        </div>
        <div class="flex flex-wrap justify-center items-center gap-8 md:gap-12 max-w-4xl mx-auto">
            <span class="text-2xl font-semibold">Behance</span>
            <span class="text-3xl font-medium text-blue-500">Google</span>
            <span class="text-2xl italic">dribbble</span>
            <span class="text-2xl font-semibold text-purple-600">uplabs</span>
            <span class="text-xl font-medium">99designs</span>
        </div>
    </section>

    <!-- Portfolio 作品集画廊 -->
    <section id="portfolio" class="w-full px-6 md:px-16 py-20">
        <div class="text-center mb-12">
            <h3 class="text-xl font-medium">持续更新</h3>
            <h2 class="text-3xl font-bold text-primary mt-1">作品集.</h2>
        </div>
        <div class="grid grid-cols-2 md:grid-cols-3 gap-4 max-w-5xl mx-auto">
            <img src="https://images.unsplash.com/photo-1513475382585-d06e58bcb0e0?w=400&auto=format&fit=crop" alt="品牌视觉作品" class="w-full h-48 object-cover hover:scale-105 transition-transform duration-300">
            <img src="https://images.unsplash.com/photo-1594627840770-ba94904e6f80?w=400&auto=format&fit=crop" alt="静物商业摄影" class="w-full h-48 object-cover hover:scale-105 transition-transform duration-300">
            <img src="https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?w=400&auto=format&fit=crop" alt="室内空间设计" class="w-full h-48 object-cover hover:scale-105 transition-transform duration-300">
            <img src="https://images.unsplash.com/photo-1518455027359-f3f8164ba6bd?w=400&auto=format&fit=crop" alt="简约产品展示" class="w-full h-48 object-cover hover:scale-105 transition-transform duration-300">
            <img src="https://images.unsplash.com/photo-1604871000636-074fa5117945?w=400&auto=format&fit=crop" alt="材质视觉方案" class="w-full h-48 object-cover hover:scale-105 transition-transform duration-300">
            <img src="https://images.unsplash.com/photo-1585076641399-5c06d1b3365f?w=400&auto=format&fit=crop" alt="极简软装设计" class="w-full h-48 object-cover hover:scale-105 transition-transform duration-300">
        </div>
        <div class="w-32 h-6 red-line mx-auto mt-10 opacity-60"></div>
    </section>

    <!-- Contact 底部联系区域 -->
    <section id="contact" class="w-full px-6 md:px-16 py-16 bg-white text-center">
        <h2 class="text-3xl font-bold text-primary mb-4">联系我.</h2>
        <p class="text-gray-600 text-sm max-w-xl mx-auto mb-10">
            设计的本质是传递真诚，期待与各行各业的品牌、创作者交流合作，无论项目大小，都会用心打磨每一份视觉方案。
        </p>
        <div class="text-3xl font-bold italic mb-8">张明｜创意设计师</div>
        <div class="flex justify-center gap-6 text-gray-700 mb-8">
            <i class="fa fa-weibo fa-lg"></i>
            <i class="fa fa-wechat fa-lg"></i>
            <i class="fa fa-dribbble fa-lg"></i>
            <i class="fa fa-linkedin fa-lg"></i>
        </div>
        <p class="text-xs text-gray-400">© 2026 张明设计工作室 保留所有权利</p>
    </section>

    <!-- 平滑滚动锚点JS -->
    <script>
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>

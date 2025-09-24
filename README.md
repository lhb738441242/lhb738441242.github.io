<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>欢迎2025级新同学</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdn.jsdelivr.net/npm/font-awesome@4.7.0/css/font-awesome.min.css" rel="stylesheet">
    
    <!-- 配置Tailwind自定义颜色和字体 -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        neon: {
                            pink: '#ff00ff',
                            blue: '#00ffff',
                            green: '#00ff00',
                            yellow: '#ffff00',
                            orange: '#ff7f00',
                            purple: '#8a2be2',
                            red: '#ff0000'
                        }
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
            .text-shadow-neon {
                text-shadow: 0 0 5px currentColor, 0 0 10px currentColor, 0 0 15px currentColor;
            }
            .circle-char {
                display: inline-flex;
                align-items: center;
                justify-content: center;
                width: 2.5rem;
                height: 2.5rem;
                margin: 0.25rem;
                border-radius: 50%;
                border: 2px solid currentColor;
                font-weight: bold;
                animation: pulse 2s infinite alternate;
            }
            @keyframes pulse {
                0% {
                    box-shadow: 0 0 5px currentColor, 0 0 10px currentColor;
                    transform: scale(1);
                }
                100% {
                    box-shadow: 0 0 10px currentColor, 0 0 20px currentColor, 0 0 30px currentColor;
                    transform: scale(1.05);
                }
            }
        }
    </style>
</head>
<body class="bg-gray-900 min-h-screen flex flex-col items-center justify-center p-4">
    <!-- 页面容器 -->
    <div class="text-center max-w-4xl mx-auto">
        <!-- 欢迎信息第一行 -->
        <div class="text-white text-[clamp(1.5rem,4vw,2.5rem)] font-bold mb-8 text-shadow-lg">
            欢迎2025级新同学加入
        </div>
        
        <!-- 实验室名称，每个字用彩色圆形包围 -->
        <div class="flex flex-wrap justify-center">
            <!-- 智能Web应用与大数据技术实验室 -->
            <div class="circle-char text-neon-pink" style="animation-delay: 0s;">智</div>
            <div class="circle-char text-neon-blue" style="animation-delay: 0.1s;">能</div>
            <div class="circle-char text-neon-green" style="animation-delay: 0.2s;">W</div>
            <div class="circle-char text-neon-yellow" style="animation-delay: 0.3s;">e</div>
            <div class="circle-char text-neon-orange" style="animation-delay: 0.4s;">b</div>
            <div class="circle-char text-neon-purple" style="animation-delay: 0.5s;">应</div>
            <div class="circle-char text-neon-red" style="animation-delay: 0.6s;">用</div>
            <div class="circle-char text-neon-pink" style="animation-delay: 0.7s;">与</div>
            <div class="circle-char text-neon-blue" style="animation-delay: 0.8s;">大</div>
            <div class="circle-char text-neon-green" style="animation-delay: 0.9s;">数</div>
            <div class="circle-char text-neon-yellow" style="animation-delay: 1.0s;">据</div>
            <div class="circle-char text-neon-orange" style="animation-delay: 1.1s;">技</div>
            <div class="circle-char text-neon-purple" style="animation-delay: 1.2s;">术</div>
            <div class="circle-char text-neon-red" style="animation-delay: 1.3s;">实</div>
            <div class="circle-char text-neon-pink" style="animation-delay: 1.4s;">验</div>
            <div class="circle-char text-neon-blue" style="animation-delay: 1.5s;">室</div>
        </div>
        
        <!-- 装饰元素 -->
        <div class="mt-12 flex justify-center space-x-6">
            <i class="fa fa-lightbulb-o text-neon-yellow text-4xl animate-pulse" style="animation-duration: 3s;"></i>
            <i class="fa fa-code text-neon-blue text-4xl animate-pulse" style="animation-duration: 3.5s;"></i>
            <i class="fa fa-database text-neon-green text-4xl animate-pulse" style="animation-duration: 4s;"></i>
        </div>
    </div>
    
    <script>
        // 为每个圆形字符添加随机颜色变化效果
        document.addEventListener('DOMContentLoaded', () => {
            const chars = document.querySelectorAll('.circle-char');
            const colors = [
                'text-neon-pink', 
                'text-neon-blue', 
                'text-neon-green', 
                'text-neon-yellow', 
                'text-neon-orange', 
                'text-neon-purple', 
                'text-neon-red'
            ];
            
            // 每3秒更换一次颜色
            setInterval(() => {
                chars.forEach(char => {
                    // 移除当前颜色类
                    colors.forEach(color => {
                        char.classList.remove(color);
                    });
                    
                    // 添加随机新颜色
                    const randomColor = colors[Math.floor(Math.random() * colors.length)];
                    char.classList.add(randomColor);
                });
            }, 3000);
        });
    </script>
</body>
</html>

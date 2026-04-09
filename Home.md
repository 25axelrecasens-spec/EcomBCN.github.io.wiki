<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AirPods Pro 3D - Solo $24.99 + Guía de Reventa</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            overflow-x: hidden;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        header {
            text-align: center;
            color: white;
            margin-bottom: 40px;
        }

        h1 {
            font-size: 3em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .subtitle {
            font-size: 1.5em;
            opacity: 0.9;
        }

        .main-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            margin-bottom: 50px;
        }

        .product-section {
            background: rgba(255,255,255,0.95);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            text-align: center;
        }

        .model-3d-container {
            height: 400px;
            margin: 20px 0;
            perspective: 1000px;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .airpods-3d {
            width: 300px;
            height: 300px;
            position: relative;
            transform-style: preserve-3d;
            transition: transform 0.1s;
            cursor: grab;
        }

        .airpods-3d:active {
            cursor: grabbing;
        }

        .earbud {
            position: absolute;
            width: 80px;
            height: 120px;
            background: linear-gradient(145deg, #f0f0f0, #e1e5e9);
            border-radius: 40px;
            box-shadow: 
                0 10px 30px rgba(0,0,0,0.3),
                inset 0 5px 10px rgba(255,255,255,0.8);
            transition: all 0.3s ease;
        }

        .earbud.left {
            transform: translateX(-50px) rotateY(20deg);
        }

        .earbud.right {
            transform: translateX(50px) rotateY(-20deg);
        }

        .case {
            position: absolute;
            bottom: -80px;
            left: 50%;
            transform: translateX(-50%);
            width: 200px;
            height: 60px;
            background: linear-gradient(145deg, #2c3e50, #34495e);
            border-radius: 15px;
            box-shadow: 
                0 15px 40px rgba(0,0,0,0.4),
                inset 0 3px 8px rgba(255,255,255,0.2);
        }

        .status-light {
            position: absolute;
            top: 5px;
            right: 10px;
            width: 8px;
            height: 8px;
            background: #00ff88;
            border-radius: 50%;
            box-shadow: 0 0 10px #00ff88;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }

        .price {
            font-size: 3em;
            color: #e74c3c;
            font-weight: bold;
            margin: 20px 0;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
        }

        .buy-btn {
            background: linear-gradient(45deg, #ff6b6b, #ee5a52);
            color: white;
            border: none;
            padding: 20px 50px;
            font-size: 1.5em;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 10px 30px rgba(231,76,60,0.4);
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .buy-btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(231,76,60,0.6);
        }

        .guide-section {
            background: rgba(255,255,255,0.95);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
        }

        .guide-price {
            font-size: 2.5em;
            color: #27ae60;
            font-weight: bold;
            margin: 20px 0;
        }

        .features {
            list-style: none;
            margin: 30px 0;
        }

        .features li {
            padding: 15px;
            margin: 10px 0;
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            border-radius: 10px;
            font-size: 1.1em;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .bundle {
            grid-column: span 2;
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            color: white;
            padding: 40px;
            border-radius: 20px;
            text-align: center;
            margin-top: 30px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        }

        .bundle-price {
            font-size: 4em;
            margin: 20px 0;
            text-shadow: 3px 3px 6px rgba(0,0,0,0.3);
        }

        .whatsapp-btn {
            background: #25D366;
            color: white;
            padding: 20px 40px;
            font-size: 1.5em;
            border-radius: 50px;
            text-decoration: none;
            display: inline-block;
            margin-top: 20px;
            box-shadow: 0 10px 30px rgba(37,211,102,0.4);
        }

        @media (max-width: 768px) {
            .main-content {
                grid-template-columns: 1fr;
            }
            .bundle {
                grid-column: span 1;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🔥 AIRPODS PRO</h1>
            <p class="subtitle">La mejor oferta del mercado - ¡Envío GRATIS!</p>
        </header>

        <div class="main-content">
            <div class="product-section">
                <h2>🎧 AirPods Pro</h2>
                <div class="model-3d-container">
                    <div class="airpods-3d" id="airpods3D">
                        <div class="earbud left"></div>
                        <div class="earbud right"></div>
                        <div class="case">
                            <div class="status-light"></div>
                        </div>
                    </div>
                </div>
                <div class="price">$<span>24</span>,<span>99</span></div>
                <button class="buy-btn" onclick="buyNow('airpods')">🛒 COMPRAR AHORA</button>
                <p style="margin-top: 20px; font-size: 1.2em; color: #666;">
                    ✅ Originales • ✅ Sellados • ✅ Factura
                </p>
            </div>

            <div class="guide-section">
                <h2>📈 GUÍA DE REVENTA</h2>
                <div class="guide-price">$5</div>
                <ul class="features">
                    <li>💰 Gana $100+ por cada par revendido</li>
                    <li>📱 Lista de 50+ compradores garantizados</li>
                    <li>🚀 Scripts de venta probados</li>
                    <li>🌎 Plataformas secretas de reventa</li>
                    <li>⚡ Revende en 24 horas</li>
                </ul>
                <button class="buy-btn" onclick="buyNow('guide')">📚 OBTENER GUÍA</button>
            </div>

            <div class="bundle">
                <h2>🎯 PACK COMPLETO</h2>
                <div class="bundle-price">$29,99</div>
                <p><strong>AirPods + Guía de Reventa</strong><br>
                <small>Ahorra $5 - ¡El combo perfecto!</small></p>
                <a href="https://wa.me/1234567890?text=Hola%20quiero%20el%20PACK%20COMPLETO%20AirPods%20+%20Guía%20($29.99)" 
                   class="whatsapp-btn" target="_blank">
                   💬 PEDIR POR WHATSAPP
                </a>
            </div>
        </div>
    </div>

    <script>
        // 3D AirPods Interaction
        const airpods3D = document.getElementById('airpods3D');
        let rotationX = 0;
        let rotationY = 0;
        let isDragging = false;
        let previousMouseX = 0;
        let previousMouseY = 0;

        airpods3D.addEventListener('mousedown', startDrag);
        document.addEventListener('mousemove', drag);
        document.addEventListener('mouseup', endDrag);
        document.addEventListener('mouseleave', endDrag);

        function startDrag(e) {
            isDragging = true;
            previousMouseX = e.clientX;
            previousMouseY = e.clientY;
        }

        function drag(e) {
            if (!isDragging) return;
            
            const deltaX = e.clientX - previousMouseX;
            const deltaY = e.clientY - previousMouseY;
            
            rotationY += deltaX * 0.5;
            rotationX += deltaY * 0.5;
            
            rotationX = Math.max(-45, Math.min(45, rotationX));
            rotationY = rotationY % 360;
            
            airpods3D.style.transform = `rotateX(${rotationX}deg) rotateY(${rotationY}deg)`;
            
            previousMouseX = e.clientX;
            previousMouseY = e.clientY;
        }

        function endDrag() {
            isDragging = false;
        }

        // Auto rotation
        setInterval(() => {
            if (!isDragging) {
                rotationY += 0.5;
                airpods3D.style.transform = `rotateX(${rotationX}deg) rotateY(${rotationY}deg)`;
            }
        }, 50);

        // Buy buttons
        function buyNow(product) {
            const messages = {
                'airpods': '¡Hola! Quiero comprar los AirPods Pro por $24.99 💸',
                'guide': '¡Hola! Quiero la Guía de Reventa por $5 📈'
            };
            
            const phone = '1234567890'; // Cambia por tu número real
            window.open(`https://wa.me/${phone}?text=${encodeURIComponent(messages[product])}`, '_blank');
        }

        // Hover effects for earbuds
        const earbuds = document.querySelectorAll('.earbud');
        earbuds.forEach((earbud, index) => {
            earbud.addEventListener('mouseenter', function() {
                this.style.transform = `translateX(${index === 0 ? '-60px' : '60px'}) rotateY(${index === 0 ? '30deg' : '-30deg'}) scale(1.1)`;
            });
            
            earbud.addEventListener('mouseleave', function() {
                this.style.transform = `translateX(${index === 0 ? '-50px' : '50px'}) rotateY(${index === 0 ? '20deg' : '-20deg'})`;
            });
        });
    </script>
</body>
</html>

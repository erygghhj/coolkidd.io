<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>触控画板</title>
    <style>
        body {
            margin: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            background: #f0f0f0;
            touch-action: none;
        }

        #toolbar {
            display: flex;
            gap: 10px;
            padding: 15px;
            background: #fff;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            width: 100%;
            position: fixed;
            top: 0;
        }

        .color-btn {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            border: 2px solid #ddd;
            cursor: pointer;
            transition: transform 0.2s;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .color-btn.active {
            transform: scale(1.1);
            border-color: #666;
        }

        .eraser-btn {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            border: 2px solid #ddd;
            background: #fff;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 12px;
            color: #666;
            position: relative;
        }

        .eraser-btn::before {
            content: "擦";
            position: absolute;
            font-size: 14px;
            transform: rotate(-15deg);
        }

        #canvas-container {
            position: relative;
            width: 100vw;
            height: calc(100vh - 160px);
            background: #fff;
            margin-top: 60px;
        }

        #canvas {
            touch-action: none;
            background: #fff;
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
        }

        #controls {
            display: flex;
            gap: 10px;
            margin-top: 15px;
            padding: 15px;
            background: #fff;
            box-shadow: 0 -2px 8px rgba(0,0,0,0.1);
            width: 100%;
            position: fixed;
            bottom: 0;
            flex-wrap: wrap;
        }

        button {
            padding: 10px 20px;
            border: none;
            border-radius: 20px;
            background: #4CAF50;
            color: white;
            cursor: pointer;
            transition: background 0.3s;
        }

        button:hover {
            background: #45a049;
        }

        .brush-size {
            width: 100px;
            margin: 0 10px;
        }

        .label-text {
            font-size: 12px;
            color: #666;
            margin-top: 5px;
            text-align: center;
        }
    </style>
</head>
<body>
    <div id="toolbar">
        <div class="color-btn" style="background: #ff4444" data-color="#ff4444"></div>
        <div class="color-btn" style="background: #4488ff" data-color="#4488ff"></div>
        <div class="color-btn" style="background: #44ff44" data-color="#44ff44"></div>
        <div class="color-btn" style="background: #ffff44" data-color="#ffff44"></div>
        <div class="color-btn" style="background: #ff44ff" data-color="#ff44ff"></div>
        <div class="color-btn" style="background: #44ffff" data-color="#44ffff"></div>
        <div class="eraser-btn">橡皮擦</div>
    </div>

    <div id="canvas-container">
        <canvas id="canvas"></canvas>
    </div>

    <div id="controls">
        <div style="margin: 0 10px;">
            <input type="range" class="brush-size" min="1" max="50" value="5" oninput="brushSize = this.value">
            <span class="label-text">调整粗细</span>
        </div>
        <button onclick="clearCanvas()">清空画板</button>
        <button onclick="saveImage()">保存图片</button>
    </div>

    <script>
        const canvas = document.getElementById('canvas');
        const ctx = canvas.getContext('2d');
        let isDrawing = false;
        let lastX = 0;
        let lastY = 0;
        let currentColor = '#ff4444';
        let brushSize = 5;

        // 初始化画布尺寸
        function resizeCanvas() {
            canvas.width = canvas.offsetWidth;
            canvas.height = canvas.offsetHeight;
        }

        // 绘图开始
        function startDrawing(e) {
            isDrawing = true;
            const rect = canvas.getBoundingClientRect();
            [lastX, lastY] = [e.offsetX || e.touches[0].clientX - rect.left, 
                            e.offsetY || e.touches[0].clientY - rect.top];
        }

        // 绘制过程
        function draw(e) {
            if (!isDrawing) return;
            
            const rect = canvas.getBoundingClientRect();
            ctx.beginPath();
            ctx.moveTo(lastX, lastY);
            ctx.lineTo(e.offsetX || e.touches[0].clientX - rect.left, 
                      e.offsetY || e.touches[0].clientY - rect.top);
            ctx.strokeStyle = currentColor;
            ctx.lineWidth = brushSize;
            ctx.lineCap = 'round';
            ctx.lineJoin = 'round';
            ctx.stroke();

            [lastX, lastY] = [e.offsetX || e.touches[0].clientX - rect.left, 
                            e.offsetY || e.touches[0].clientY - rect.top];
        }

        // 绘图结束
        function endDrawing() {
            isDrawing = false;
        }

        // 颜色选择
        document.querySelectorAll('.color-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.color-btn').forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                currentColor = btn.dataset.color;
            });
        });

        // 橡皮擦功能
        document.querySelector('.eraser-btn').addEventListener('click', () => {
            currentColor = '#ffffff';
            document.querySelectorAll('.color-btn').forEach(b => b.classList.remove('active'));
        });

        // 清空画布
        function clearCanvas() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
        }

        // 保存图片
        function saveImage() {
            const link = document.createElement('a');
            link.download = 'my-drawing.png';
            link.href = canvas.toDataURL();
            link.click();
        }

        // 事件监听
        canvas.addEventListener('mousedown', startDrawing);
        canvas.addEventListener('mousemove', draw);
        canvas.addEventListener('mouseup', endDrawing);
        canvas.addEventListener('mouseout', endDrawing);

        canvas.addEventListener('touchstart', (e) => {
            e.preventDefault();
            startDrawing(e);
        });
        canvas.addEventListener('touchmove', (e) => {
            e.preventDefault();
            draw(e);
        });
        canvas.addEventListener('touchend', (e) => {
            e.preventDefault();
            endDrawing();
        });

        // 初始化
        window.addEventListener('resize', () => {
            resizeCanvas();
            ctx.fillStyle = '#fff';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
        });
        resizeCanvas();
    </script>
</body>
</html>

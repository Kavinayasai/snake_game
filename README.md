# snake_game
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Built Snake Game</title>
    <style>
        body {
            background-color: #0f172a;
            color: #fff;
            font-family: Arial, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
        }
        h1 { margin-bottom: 10px; color: #38bdf8; }
        #score-board {
            display: flex;
            gap: 20px;
            font-size: 1.2rem;
            margin-bottom: 15px;
            background: #1e293b;
            padding: 10px 20px;
            border-radius: 8px;
        }
        canvas {
            background-color: #1e293b;
            border: 4px solid #38bdf8;
            border-radius: 8px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.5);
        }
    </style>
</head>
<body>

    <h1>🐍 Classic Snake AI</h1>
    <div id="score-board">
        <div>SCORE: <span id="score">0</span></div>
        <div>HIGH SCORE: <span id="high-score">0</span></div>
    </div>
    <canvas id="gameCanvas" width="400" height="400"></canvas>

    <script>
        const canvas = document.getElementById("gameCanvas");
        const ctx = canvas.getContext("2d");
        const scoreElement = document.getElementById("score");
        const highScoreElement = document.getElementById("high-score");

        const gridSize = 20;
        const tileCount = canvas.width / gridSize;

        let snake = [{x: 10, y: 10}];
        let food = {x: 15, y: 15};
        let dx = 1;
        let dy = 0;
        let score = 0;
        let highScore = 0;
        let gameInterval;

        function startGame() {
            clearInterval(gameInterval);
            snake = [{x: 10, y: 10}];
            dx = 1; dy = 0; score = 0;
            scoreElement.innerText = score;
            generateFood();
            gameInterval = setInterval(update, 100);
        }

        function update() {
            const head = {x: snake[0].x + dx, y: snake[0].y + dy};

            // Wall collision or self collision check
            if (head.x < 0 || head.x >= tileCount || head.y < 0 || head.y >= tileCount || collision(head)) {
                if (score > highScore) {
                    highScore = score;
                    highScoreElement.innerText = highScore;
                }
                alert("Game Over! Press OK to restart.");
                startGame();
                return;
            }

            snake.unshift(head);

            // Food collision check
            if (head.x === food.x && head.y === food.y) {
                score += 10;
                scoreElement.innerText = score;
                generateFood();
            } else {
                snake.pop();
            }

            draw();
        }

        function collision(head) {
            return snake.some((segment, index) => index !== 0 && segment.x === head.x && segment.y === head.y);
        }

        function generateFood() {
            food.x = Math.floor(Math.random() * tileCount);
            food.y = Math.floor(Math.random() * tileCount);
            // Ensure food doesn't spawn on snake
            if (snake.some(s => s.x === food.x && s.y === food.y)) generateFood();
        }

        function draw() {
            ctx.fillStyle = "#1e293b";
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Draw Snake
            snake.forEach((segment, index) => {
                ctx.fillStyle = index === 0 ? "#4ade80" : "#22c55e";
                ctx.fillRect(segment.x * gridSize, segment.y * gridSize, gridSize - 2, gridSize - 2);
            });

            // Draw Food
            ctx.fillStyle = "#ef4444";
            ctx.fillRect(food.x * gridSize, food.y * gridSize, gridSize - 2, gridSize - 2);
        }

        window.addEventListener("keydown", e => {
            switch(e.key) {
                case "ArrowUp": if (dy === 0) { dx = 0; dy = -1; } break;
                case "ArrowDown": if (dy === 0) { dx = 0; dy = 1; } break;
                case "ArrowLeft": if (dx === 0) { dx = -1; dy = 0; } break;
                case "ArrowRight": if (dx === 0) { dx = 1; dy = 0; } break;
            }
        });

        startGame();
    </script>
</body>
</html>

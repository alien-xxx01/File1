<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A Special Question</title>
    <style>
        /* CSS Variables for easy styling */
        :root {
            --bg-top: #ffdde1;
            --bg-bottom: #ee9ca7;
            --card-bg: rgba(255, 255, 255, 0.9);
            --text-main: #4a4a4a;
            --accent: #ff4d6d;
            --accent-hover: #ff758f;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }

        body, html {
            height: 100%;
            width: 100%;
            overflow: hidden;
        }

        /* Soft pink gradient background */
        body {
            background: linear-gradient(to bottom, var(--bg-top), #ffffff);
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        /* The Card Container */
        .card {
            background: var(--card-bg);
            padding: 40px 30px;
            border-radius: 25px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
            text-align: center;
            max-width: 350px;
            width: 100%;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            opacity: 1;
            transform: scale(1);
        }

        .fade-out {
            opacity: 0;
            transform: scale(0.9);
        }

        .fade-in {
            opacity: 1;
            transform: scale(1);
        }

        /* Text Styles */
        h1 {
            font-size: 3rem;
            color: var(--text-main);
            margin-bottom: 5px;
        }

        .subtitle {
            font-weight: 300;
            font-size: 1.1rem;
            color: #777;
            margin-bottom: 25px;
            letter-spacing: 1px;
        }

        .question-box {
            border: 1.5px solid var(--bg-bottom);
            padding: 15px;
            border-radius: 15px;
            margin-bottom: 30px;
            font-size: 1.2rem;
            color: var(--text-main);
            font-weight: 500;
        }

        /* Buttons Section */
        .btn-group {
            display: flex;
            gap: 15px;
            justify-content: center;
        }

        button {
            padding: 12px 30px;
            border: none;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s ease;
            outline: none;
        }

        .btn-yes {
            background-color: var(--accent);
            color: white;
            box-shadow: 0 4px 15px rgba(255, 77, 109, 0.3);
        }

        .btn-yes:hover {
            background-color: var(--accent-hover);
            transform: translateY(-2px);
        }

        .btn-no {
            background-color: #f0f0f0;
            color: #888;
        }

        .btn-no:hover {
            background-color: #e5e5e5;
        }

        button:active {
            transform: scale(0.95);
        }

        .emoji-big {
            font-size: 3rem;
            margin-top: 15px;
            display: block;
        }
    </style>
</head>
<body>

    <div class="card" id="mainCard">
        <div id="content">
            <h1>Hey</h1>
            <p class="subtitle">I have a serious question</p>
            <div class="question-box">
                Would you be my Valentine?
            </div>
            <div class="btn-group">
                <button class="btn-yes" onclick="handleResponse('YES')">Yes</button>
                <button class="btn-no" onclick="handleResponse('NO')">No</button>
            </div>
        </div>
    </div>

    <script>
        let clickCount = 0;
        const phone = "212682369915";

        function handleResponse(choice) {
            const card = document.getElementById('mainCard');
            const content = document.getElementById('content');

            // Trigger fade out animation
            card.classList.add('fade-out');

            setTimeout(() => {
                if (choice === 'YES') {
                    // Success State
                    content.innerHTML = `
                        <h1 style="font-size: 2.5rem;">YaaaY 💞💞</h1>
                        <span class="emoji-big">🥰</span>
                    `;
                    sendWhatsApp("She clicked YES 💞");
                } 
                else if (choice === 'NO' && clickCount === 0) {
                    // First No Attempt
                    clickCount++;
                    content.innerHTML = `
                        <h1 style="font-size: 2.5rem;">Sure??</h1>
                        <p class="subtitle">Think about it again...</p>
                        <div class="btn-group" style="margin-top:20px;">
                            <button class="btn-yes" onclick="handleResponse('YES')">Yes</button>
                            <button class="btn-no" onclick="handleResponse('NO')">No</button>
                        </div>
                    `;
                } 
                else if (choice === 'NO' && clickCount === 1) {
                    // Second No Attempt
                    content.innerHTML = `
                        <h1 style="font-size: 1.8rem;">Siri tqawdi blash.</h1>
                        <span class="emoji-big">🙄</span>
                    `;
                    sendWhatsApp("She clicked NO 😅");
                }

                // Fade back in
                card.classList.remove('fade-out');
                card.classList.add('fade-in');
            }, 400);
        }

        function sendWhatsApp(message) {
            const encodedMsg = encodeURIComponent(message);
            const url = `https://wa.me/${phone}?text=${encodedMsg}`;
            
            // Short delay to let the user see the result before redirecting
            setTimeout(() => {
                window.location.href = url;
            }, 1500);
        }
    </script>
</body>
</html>

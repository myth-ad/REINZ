<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Michaellinnian Perpetual Brotherhood</title>
    <style>
        /* CSS: Aesthetics and Glowing Effect */
        :root {
            --glow: #8a2be2; /* Violet */
            --bg: #000000;
        }

        body {
            background-color: var(--bg);
            background-image: url('https://images.unsplash.com/photo-1506318137071-a8e063b4bae0?q=80&w=2000'); /* Replace with your photo URL */
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            color: #d1b3ff;
            font-family: 'Segoe UI', sans-serif;
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .glowing {
            color: #ffffff;
            text-shadow: 0 0 10px var(--glow), 0 0 20px var(--glow);
        }

        #login-gate {
            background: rgba(0, 0, 0, 0.85);
            padding: 40px;
            border: 2px solid var(--glow);
            border-radius: 15px;
            text-align: center;
            margin-top: 15vh;
        }

        input {
            background: #1a1a1a;
            border: 1px solid var(--glow);
            color: white;
            padding: 10px;
            margin: 10px;
            border-radius: 5px;
            display: block;
            width: 250px;
        }

        button {
            background: var(--glow);
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            margin-top: 10px;
        }

        #main-content { display: none; width: 100%; max-width: 800px; }

        table {
            width: 100%;
            border-collapse: collapse;
            background: rgba(0,0,0,0.6);
            margin-top: 20px;
        }

        th, td { border: 1px solid var(--glow); padding: 12px; text-align: left; }
       
        footer { margin-top: 50px; font-size: 0.8em; text-align: center; }
    </style>
</head>
<body>

    <!-- Login Section -->
    <div id="login-gate">
        <h1 class="glowing">Michaellinnian Perpetual Brotherhood</h1>
        <p>Please enter credentials to enter.</p>
        <input type="text" id="familyCode" placeholder="Family Code">
        <input type="text" id="lastName" placeholder="Last Name">
        <button onclick="checkAccess()">Enter Site</button>
    </div>

    <!-- Main Content (Hidden until Login) -->
    <div id="main-content">
        <h1 class="glowing">Michaellinnian Perpetual Brotherhood</h1>
       
        <div id="info">
            <h2>About</h2>
            <p>Welcome, Brother. This is our private digital sanctuary.</p>
        </div>

        <div id="members">
            <h2>Members Database</h2>
            <table>
                <tr>
                    <th>Code</th><th>Last Name</th><th>First Name</th>
                    <th>Address</th><th>Birthday</th><th>Contact</th>
                </tr>
                <!-- Add members here -->
                <tr>
                    <td>MPB001</td><td>Doe</td><td>John</td>
                    <td>123 Street</td><td>01-01-1990</td><td>0912-345-6789</td>
                </tr>
            </table>
        </div>

        <footer>
            &copy; 2026 Michaellinnian Perpetual Brotherhood. All Rights Reserved.
        </footer>
    </div>

    <script>
        // Interactive Logic
        function checkAccess() {
            const code = document.getElementById('familyCode').value;
            const name = document.getElementById('lastName').value;

            // Simple validation logic
            if (code === "BROTHER1" && name === "Smith") {
                document.getElementById('login-gate').style.display = 'none';
                document.getElementById('main-content').style.display = 'block';
            } else {
                alert("Access Denied: Incorrect Credentials");
            }
        }
    </script>
</body>
</html>

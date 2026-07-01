<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Static Web Page</title>
    <style>
        /* Basic CSS Reset & Styling */
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f9;
            color: #333;
            line-height: 1.6;
        }
        header {
            background-color: #007bff;
            color: white;
            padding: 20px;
            text-align: center;
        }
        nav {
            background-color: #333;
            text-align: center;
        }
        nav a {
            color: white;
            padding: 14px 20px;
            text-transform: uppercase;
            text-decoration: none;
            display: inline-block;
        }
        nav a:hover {
            background-color: #007bff;
        }
        .container {
            max-width: 800px;
            margin: 20px auto;
            padding: 20px;
            background: white;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }
        footer {
            text-align: center;
            padding: 15px;
            background-color: #333;
            color: white;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
    </style>
</head>
<body>

    <header>
        <h1>Welcome to My Static Website</h1>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#services">Services</a>
    </nav>

    <div class="container">
        <h2>About This Page</h2>
        <p>This is a complete static web page built natively with HTML5 and styled via CSS.</p>
        <p>Static pages deliver fixed content directly to web browsers without relying on databases or real-time server-side scripts like PHP or Python.</p>
    </div>

    <footer>
        <p>&copy; 2026 My Static Website. All rights reserved.</p>
    </footer>

</body>
</html>

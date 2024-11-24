<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Knockcaps - Creative Portfolio</title>
    <style>
        /* General body settings */
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            background-color: #f7f7f7;
            color: #333;
        }

        /* Header/Navbar */
        .navbar {
            background: #333;
            color: white;
            display: flex;
            justify-content: space-between;
            padding: 20px;
        }

        .navbar a {
            color: white;
            text-decoration: none;
            padding: 10px;
            font-weight: bold;
        }

        .navbar a:hover {
            background-color: #444;
            border-radius: 5px;
        }

        /* Main content container */
        .container {
            display: flex;
            justify-content: space-between;
            padding: 20px;
        }

        /* Left Column */
        .main-content {
            flex: 70%;
            padding-right: 20px;
        }

        /* Right Column */
        .sidebar {
            flex: 30%;
            background-color: #f1f1f1;
            padding: 20px;
            border-radius: 10px;
        }

        /* Card styling for updates */
        .update-card {
            background: #fff;
            margin-bottom: 20px;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .update-card:hover {
            transform: scale(1.02);
            box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
        }

        .update-card h3 {
            margin: 0;
            font-size: 22px;
        }

        .update-card p {
            margin: 10px 0;
            font-size: 16px;
        }

        .btn {
            background: #007bff;
            color: white;
            padding: 10px 20px;
            text-decoration: none;
            border-radius: 5px;
            font-size: 16px;
            display: inline-block;
            transition: background 0.3s ease;
        }

        .btn:hover {
            background: #0056b3;
        }

        /* Welcome Section Style */
        .welcome {
            background: linear-gradient(45deg, #e3e3e3, #f8c8c8); /* Gradient สีพาสเทล */
            color: #333;
            text-align: center;
            padding: 50px 20px;
            animation: fadeIn 2s ease-in-out; /* Fade In Animation */
        }

        @keyframes fadeIn {
            0% { opacity: 0; }
            100% { opacity: 1; }
        }

        .welcome h1 {
            font-size: 40px;
            font-weight: bold;
        }

        .welcome p {
            font-size: 20px;
            margin: 20px 0;
        }

        /* About Section */
        .about {
            background: #f0f8ff;
            padding: 30px 20px;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        }

        /* Footer */
        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 20px;
            position: fixed;
            bottom: 0;
            width: 100%;
        }

    </style>
</head>
<body>
    <!-- Header/Navbar -->
    <div class="navbar">
        <div><a href="#">Knockcaps</a></div>
        <div>
            <a href="#home">Home</a>
            <a href="#updates">Updates</a>
            <a href="#about">About</a>
            <a href="#contact">Contact</a>
        </div>
    </div>

    <!-- Welcome Section (First section) -->
    <div class="welcome">
        <h1>Welcome to Knockcaps</h1>
        <p>Your gateway to creative games and animations. Explore our projects and updates below!</p>
        <a href="#updates" class="btn">Explore Updates</a>
    </div>

    <!-- Main Content Section -->
    <div class="container">
        <!-- Main Content (left column) -->
        <div class="main-content">
            <h2>Latest Updates</h2>

            <!-- Update Cards -->
            <div class="update-card">
                <h3>Project XYZ - New Character Designs</h3>
                <p>We’ve finalized the character designs for our upcoming game! Check out the latest artwork and inspirations behind them.</p>
                <a href="#read-more" class="btn">Read More</a>
            </div>

            <div class="update-card">
                <h3>Animation Short Progress</h3>
                <p>Storyboard complete! Next step: bringing it to life with dynamic animation.</p>
                <a href="#read-more" class="btn">Read More</a>
            </div>

            <div class="update-card">
                <h3>New Game Mechanics Revealed</h3>
                <p>We've added a new gameplay feature that will change the way players experience our game. Learn all about it here!</p>
                <a href="#read-more" class="btn">Read More</a>
            </div>
        </div>

        <!-- Sidebar (right column) -->
        <div class="sidebar">
            <h2>About Knockcaps</h2>
            <p>Knockcaps is a creative hub showcasing unique projects in game development and animation. We aim to bring fresh ideas and innovative concepts to life through our work. Join us on this creative journey!</p>
            <a href="#support" class="btn">Support Us</a>
        </div>
    </div>

    <!-- Footer Section -->

    <!-- Modal for "Read More" content -->
    <div id="read-more" style="display:none; padding: 20px; background-color: #fff; border-radius: 10px; box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1); margin: 20px;">
        <h2>Project XYZ - New Character Designs</h2>
        <p>We’ve finalized the character designs for our upcoming game! The designs are inspired by a blend of modern art styles and classic gaming elements, ensuring a fresh yet familiar look for players. Each character will have unique traits, personalities, and abilities that will add depth to the overall gameplay experience.</p>
        <a href="javascript:void(0);" onclick="document.getElementById('read-more').style.display='none';" class="btn">Close</a>
    </div>

</body>
</html>

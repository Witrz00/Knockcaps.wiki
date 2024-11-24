<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Knockcaps - Updates</title>
    <link rel="stylesheet" href="styles.css">
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f5f5f5;
            color: #333333;
        }

        header {
            background: linear-gradient(45deg, #a6c1ee, #fbc2eb);
            padding: 20px 0;
            text-align: center;
            color: #ffffff;
        }

        header h1 {
            font-size: 2.5rem;
            margin: 0;
        }

        nav {
            display: flex;
            justify-content: center;
            background-color: #444444;
        }

        nav a {
            color: #ffffff;
            padding: 15px 20px;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            background-color: #333333;
        }

        .updates-container {
            max-width: 1200px;
            margin: 20px auto;
            padding: 20px;
            background-color: #ffffff;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
        }

        .update-item {
            display: flex;
            flex-direction: row;
            margin-bottom: 20px;
            border-bottom: 1px solid #dddddd;
            padding-bottom: 20px;
        }

        .update-item:last-child {
            border-bottom: none;
        }

        .update-thumbnail {
            flex: 1;
            max-width: 150px;
            margin-right: 20px;
        }

        .update-thumbnail img {
            width: 100%;
            border-radius: 10px;
        }

        .update-content {
            flex: 2;
        }

        .update-content h3 {
            font-size: 1.5rem;
            margin: 0;
        }

        .update-content p {
            margin: 10px 0;
        }

        .read-more {
            display: inline-block;
            padding: 10px 20px;
            color: #ffffff;
            background-color: #007bff;
            text-decoration: none;
            border-radius: 5px;
            transition: background-color 0.3s ease;
        }

        .read-more:hover {
            background-color: #0056b3;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <h1>Knockcaps Updates</h1>
    </header>

    <!-- Navigation -->
    <nav>
        <a href="index.html">Home</a>
        <a href="updates.html" class="active">Updates</a>
        <a href="about.html">About</a>
        <a href="contact.html">Contact</a>
    </nav>

    <!-- Main Content -->
    <div class="updates-container">
        <!-- Update Item 1 -->
        <div class="update-item">
            <div class="update-thumbnail">
                <img src="thumbnail1.jpg" alt="Project Image 1">
            </div>
            <div class="update-content">
                <h3>Project XYZ: New Gameplay Features</h3>
                <p>Explore the exciting new mechanics we've added to Project XYZ. Experience enhanced dynamics and immersive gameplay.</p>
                <a href="update-detail1.html" class="read-more">Read More</a>
            </div>
        </div>

        <!-- Update Item 2 -->
        <div class="update-item">
            <div class="update-thumbnail">
                <img src="thumbnail2.jpg" alt="Project Image 2">
            </div>
            <div class="update-content">
                <h3>Animation Short: Behind the Scenes</h3>
                <p>Go behind the scenes of our latest animation short. Meet the team and discover the magic of creation.</p>
                <a href="update-detail2.html" class="read-more">Read More</a>
            </div>
        </div>
    </div>
</body>
</html>

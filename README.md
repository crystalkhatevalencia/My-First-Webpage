# My-First-Webpage
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Webpage</title>

    <style>
        body {
            background-color: #BF77F6;
            font-family: Arial, sans-serif;
            text-align: center;
            padding: 40px;
        }

        h1 {
            color: #f2d3bc;
            font-size: 36px;
        }

        p {
            color: #FFC5DE;
            font-size: 18px;
            line-height: 1.6;
            max-width: 700px;
            margin: 20px auto;
        }

       img {
            width: 300px;
            height: 200px;
            object-fit: cover;
            border-radius: 15px;
            margin: 20px auto;
            display: block;
        }

        button {
            background-color: #8b4513;
            color: white;
            border: none;
            padding: 12px 25px;
            font-size: 18px;
            border-radius: 8px;
            cursor: pointer;
        }

        button:hover {
            background-color: #5c2e0b;
        }
    </style>
</head>

<body>

    <h1>My First Webpage</h1>

    <p>
        My name is Crystal Khate Valencia. 
        I am a student who is interested in learning technology and web development.
        I enjoy exploring new things and learning useful skills.
        Two of my hobbies is listening to music and watching movies during my free time.
        I also enjoy spending time with my friends and family.
        I am interested in creating websites and improving my computer skills.
        My goal is to create simple and useful webpages in the future.
    </p>

    <img src="IMG_20260805122131_404.jpg"
         alt="photo">

    <br>

    <button onclick="showMessage()">Click Me</button>

    <script>
        function showMessage() {
            alert("Hello! Welcome to my webpage!");
        }
    </script>

</body>
</html>

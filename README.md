# Ex.05 Restaurant Website
## Date:07-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
```
Home.html

<!DOCTYPE html>
<html>

<head>
    <meta charset="UTF-8">
    <title>Home</title>
    <link rel="stylesheet" href="home.css">
</head>

<body>

    <div class="header">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>
    <h1>KMS Hakkim</h1>
    <h2>The Taste of India</h2>
    <div class="gallery">
        <div class="interior">
            <img src="tining.jpg">
        </div>
        <div class="interiror">
            <img src="rest inter.jpg">
        </div>
    </div>
    <div class="footer">
        &copy; Thilack (26003316)
    </div>

</body>

</html>

home.css

body {
    margin: 0;
    padding-bottom: 50px;
    background-color: rgb(19, 219, 182);
    background-image: url("KMS Hakkim .png");
    background-size: cover;
    background-attachment: fixed;
    font-family: Verdana, sans-serif;
}

.header {
    float: right;
    margin: 20px;
    padding: 15px;
    background-color: rgb(165, 249, 255);
    border: 3px solid rgb(1, 167, 147);
    border-radius: 10px;
}

.header a {
    margin: 0 25px;
    color: rgb(56, 10, 206);
    font-weight: bold;
    text-decoration: none;
}

.header a:hover {
    color: white;
}
.gallery {
     display: flex;
     justify-content: space-around;
     gap: 40px;
     margin: 30px auto;
     width: 90%;
}

.interior img, .interiror img {
       width: 100%;
    height: 350px;
    object-fit: cover;
    border: 6px solid gold;
    padding: 8px;
    background-color: cyan;
    box-shadow: 0 0 15px yellow;
}


h1 {
    clear: both;
    margin: 0 30px;
    color: rgb(3, 247, 170);
    font-size: 80px;
    text-shadow: 3px 3px 5px black;
}

h2 {
    margin: 0 35px;
    color: lavender;
    font-size: 32px;
    font-weight: normal;
    text-shadow: 2px 2px 4px black;
}

.quote, .about {
    margin: 20px 30px;
    color: white;
    text-align: center;
    font-size: 20px;
    text-shadow: 2px 2px 4px black;
}

.quote {
    color: rgb(7, 88, 187);
    font-style: italic;
}

.photos {
    text-align: center;
}

.photos img {
    width: 40%;
    height: 300px;
    margin: 10px 3%;
    object-fit: cover;
    border: 4px solid rgb(6, 227, 124);
    border-radius: 12px;
}
.footer {
    position: fixed;
    bottom: 0;
    width: 100%;
    padding: 10px 0;
    background-color: rgb(35, 233, 220);
    color: rgb(29, 9, 214);
    text-align: center;
}

menu.html

<!DOCTYPE html>
<html>

<head>
    <meta charset="UTF-8">
    <title>Menu</title>
    <link rel="stylesheet" href="menu.css">
</head>

<body>

    <div class="header">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>

    <h1>MENU</h1>

    <div class="cards">

        <div class="card">
            <img src="mushroom dum biryani.jpg" alt="Mushroom Biriyani">
            <h2>Mushroom Biriyani</h2>
            <p>Rs. 190</p>
        </div>

        <div class="card">
            <img src="nandu fry.jpg" alt="Nandu Gravy">
            <h2>Nandu Gravy</h2>
            <p>Rs. 260</p>
        </div>

        <div class="card">
            <img src="prawns Curry.jpg" alt="Prawn Curry">
            <h2>Prawn Curry</h2>
            <p>Rs. 50</p>
        </div>

        <div class="card">
            <img src="Egg Noodles .jpg" alt="Egg Noodles">
            <h2>Egg Noodles</h2>
            <p>Rs. 180</p>
        </div>

        <div class="card">
            <img src="Egg.jpg" alt="Egg Biriyani">
            <h2>Egg Biriyani</h2>
            <p>Rs. 150</p>
        </div>

        <div class="card">
            <img src="Gobi 65.jpg" alt="Gobi 65">
            <h2>Gobi 65</h2>
            <p>Rs. 220</p>
        </div>

        <div class="card">
            <img src="Fish fry.jpg" alt="Fish Fry">
            <h2>Fish Fry</h2>
            <p>Rs. 280</p>
        </div>

        <div class="card">
            <img src="Spicy Noodle.jpg" alt="Spicy periperi noodles">
            <h2>Spicy periperi noodles</h2>
            <p>Rs. 140</p>
        </div>

    </div>

    <div class="footer">
        &copy; Thilack (26003316)
    </div>

</body>

</html>

menu.css


body {
    margin: 0;
    padding-bottom: 50px;
    background-color: rgb(15, 130, 0);
    background-image: url("KMS Hakkim .png");
    background-size: cover;
    background-attachment: fixed;
    font-family: Verdana, sans-serif;
}
.header {
    float: right;
    margin: 20px;
    padding: 15px;
    background-color: rgb(0, 211, 211);
    border: 3px solid rgb(0, 255, 4);
    border-radius: 10px;
}
.header a {
    margin: 0 25px;
    color: rgb(51, 0, 255);
    font-weight: bold;
    text-decoration: none;
}
.header a:hover {
    color: white;
}
h1 {
    clear: both;
    margin: 0 30px 40px;
    color: rgb(60, 0, 255);
    font-size: 80px;
    text-shadow: 3px 3px 5px black;
}
.cards {
    display: flex;
    gap: 10px;
    margin: 0 20px;
}
.card {
    flex: 1;
    min-width: 0;
    padding: 12px;
    background-color: lavender;
    border: 3px solid rgb(0, 255, 81);
    border-radius: 12px;
    text-align: center;
}
.card img {
    width: 100%;
    height: 320px;
    object-fit: cover;
    border-radius: 10px;
}
.card h2 {
    color: indigo;
    font-size: 17px;
}
.card p {
    color: rgb(25, 15, 217);
    font-weight: bold;
}
.footer {
    position: fixed;
    bottom: 0;
    width: 100%;
    padding: 10px 0;
    background-color: rgb(9, 167, 219);
    color: rgb(43, 0, 255);
    text-align: center;
}
admin.html
<!DOCTYPE html>
<html>

<head>
    <meta charset="UTF-8">
    <title>Admin</title>
    <link rel="stylesheet" href="admin.css">
</head>

<body>

    <div class="header">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>

    <h1>ADMINISTRATION TEAM</h1>

    <div class="cards">

        <div class="card">
            <img src="profile.jpg" alt="Owner">
            <h2>A JOHN RYAN </h2>
            <p>Owner</p>
        </div>

        <div class="card">
            <img src="CM.jpeg" alt="Manager">
            <h2>CM vijay</h2>
            <p>Manager</p>
        </div>

        <div class="card">
            <img src="Sai.jpeg" alt="Head Chef">
            <h2>SHaiPallavi</h2>
            <p>Head Chef</p>
        </div>

        <div class="card">
            <img src="Yash.jpeg" alt="Operations Manager">
            <h2>Yash</h2>
            <p>Operations Manager</p>
        </div>

        <div class="card">
            <img src="Thakur.jpeg" alt="HR Manager">
            <h2>Thakur</h2>
            <p>HR Manager</p>
        </div>

        <div class="card">
            <img src="sheru.jpeg" alt="Customer Service Manager">
            <h2>Sharu Bhai</h2>
            <p>assistant manager</p>
        </div>

    </div>

    <div class="footer">
        &copy; Thilack (26003316)
    </div>
</body>

</html>

admin.css


body {
    margin: 0;
    padding-bottom: 20px;
    background-color: rgb(23, 71, 185);
    background-image: url("KMS Hakkim .png");
    background-size: cover;
    background-attachment: fixed;
    font-family: Verdana, sans-serif;
}

.header {
    float: right;
    margin: 20px;
    padding: 15px;
    background-color: rgb(0, 25, 211);
    border: 3px solid rgb(4, 255, 0);
    border-radius: 10px;
}

.header a {
    margin: 0 25px;
    color: rgb(20, 206, 153);
    font-weight: bold;
    text-decoration: none;
}

.header a:hover {
    color: white;
}

h1 {
    clear: both;
    margin: 0 30px 40px;
    color: rgb(34, 194, 225);
    font-size: 40px;
    text-shadow: 3px 3px 5px black;
}

.cards {
    display: flex;
    gap: 20px;
    margin: 0 20px;
}

.card {
    flex: 1;
    min-width: 0;
    padding: 12px;
    background-color: lavender;
    border: 3px solid rgb(14, 173, 221);
    border-radius: 12px;
    text-align: center;
}

.card img {
    width: 100%;
    height: 240px;
    object-fit: cover;
    border-radius: 110px;
}

.card h2 {
    color: indigo;
    font-size: 18px;
}

.card p {
    color: darkviolet;
    font-weight: bold;
}

.footer {
    position: fixed;
    bottom: 0;
    width: 100%;
    padding: 10px 0;
    background-color: rgb(0, 127, 211);
    color: rgb(21, 11, 200);
    text-align: center;
}


contact.html

<!DOCTYPE html>
<html>

<head>
    <meta charset="UTF-8">
    <title>Contact</title>
    <link rel="stylesheet" href="contact.css">
</head>

<body>
    <div class="header">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>
    <h1>CONTACT</h1>
    <div class="details">
        <h2>Visit us at:</h2>
        <p>
            K. M. S HAKKIM Kalyana Briyani<br>
            Puda Nagar, Pudukkottai<br>
            Tamil Nadu, India<br>
        </p>
        <h2>Phone:</h2>
        <p>+91 9696969643</p>
        <h2>Email ID:</h2>
        <p>Kmshakkim@gmail.com</p>
    </div>
    <div class="footer">
        &copy; Thilack (26003316)
    </div>
</body>

</html>

contact.css


body {
    margin: 0;
    padding-bottom: 50px;
    background-color: rgb(33, 216, 103);
    background-image: url("KMS Hakkim .png");
    background-size: cover;
    background-attachment: fixed;
    font-family: Verdana, sans-serif;
}

.header {
    float: right;
    margin: 20px;
    padding: 15px;
    background-color: rgb(25, 239, 207);
    border: 3px solid rgb(81, 0, 255);
    border-radius: 10px;
}

.header a {
    margin: 0 25px;
    color: rgb(43, 0, 255);
    font-weight: bold;
    text-decoration: none;
}

.header a:hover {
    color: white;
}

h1 {
    clear: both;
    margin: 0 20px;
    color: rgb(85, 0, 255);
    font-size: 50px;
    text-shadow: 3px 3px 5px black;
}

.details {
    margin: 20px 60px;
    color: white;
    text-shadow: 2px 2px 4px black;
}

.details h2 {
    margin: 20px 0 5px;
    color: rgb(83, 9, 211);
}

.details p {
    margin: 0;
    line-height: 1.5;
}

.footer {
    position: fixed;
    bottom: 0;
    width: 100%;
    padding: 10px 0;
    background-color: rgb(33, 178, 214);
    color: rgb(55, 14, 187);
    text-align: center;
}

```
## OUTPUT:

![alt text](<thilack/restapp/static/Screenshot 2026-12-07 012057.png>)
![alt text](<thilack/restapp/static/Screenshot 2026-12-07 012106.png>)
![alt text](<thilack/restapp/static/Screenshot 2026-12-07 012120.png>)
![alt text](<thilack/restapp/static/Screenshot 2026-12-07 012129.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.

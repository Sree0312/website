# Ex.05 Restaurant Website
# Date:
07/12/2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
index.html
```

<!DOCTYPE html>
<html>
<head>
    <title>The Hungry Palette</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Header -->
    <header>
        <h1>THE HUNGRY PALETTE</h1>
        <p>WHERE EVERY BITE TELLS A STORY</p>
    </header>

    <!-- Navigation -->
    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <!-- Promotional Banner -->
    <section class="banner">
        <h2>Delicious Food, Happy Moments!</h2>
        <p>
            Experience the joy of amazing flavours.
            From traditional favourites to exciting cuisines,
            we bring happiness to your plate.
        </p>
    </section>

    <!-- Content Sections -->
    <main>

        <section class="content-container">

            <div class="card">
                <h2>Our Menu</h2>
                <p>
                    Explore a delicious variety of dishes
                    prepared with fresh ingredients and love.
                </p>
                <a href="menu.html">Explore Menu</a>
            </div>

            <div class="card">
                <h2>Our Restaurant</h2>
                <p>
                    Enjoy a wonderful dining experience
                    with great food and a welcoming atmosphere.
                </p>
                <a href="menu.html">Discover More</a>
            </div>

            <div class="card">
                <h2>Contact Us</h2>
                <p>
                    We would love to hear from you.
                    Get in touch with us for any enquiries.
                </p>
                <a href="contact.html">Contact Now</a>
            </div>

        </section>

    </main>

    <!-- Footer -->
    <footer>
        <p>© 2026 The Hungry Palette. All Rights Reserved.</p>
        <p>Designed by Gopikha Sri</p>
    </footer>

</body>
</html>
```
menu.html
```

<!DOCTYPE html>
<html>
<head>
    <title>Menu - The Hungry Palette</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>THE HUNGRY PALETTE</h1>
    <p>WHERE EVERY BITE TELLS A STORY</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<h2 class="menu-heading">OUR DELICIOUS MENU</h2>

<section class="menu-container">

    <div class="food-card">
        <img src="img/pizza.jpg" alt="Margherita Pizza">
        <h3>Margherita Pizza</h3>
        <p>₹250</p>
    </div>

    <div class="food-card">
        <img src="img/burger.jpg" alt="Grilled Burger">
        <h3>Grilled Burger</h3>
        <p>₹180</p>
    </div>

    <div class="food-card">
        <img src="img/noodles.jpg" alt="Veg Noodles">
        <h3>Veg Noodles</h3>
        <p>₹160</p>
    </div>

    <div class="food-card">
        <img src="img/Chicken Biriyani.jpg" alt="Chicken Biryani">
        <h3>Chicken Biryani</h3>
        <p>₹280</p>
    </div>

    <div class="food-card">
        <img src="img/pasta.jpg" alt="Italian Pasta">
        <h3>Italian Pasta</h3>
        <p>₹220</p>
    </div>

    <div class="food-card">
        <img src="img/pizza.jpg" alt="Cheese Pizza">
        <h3>Cheese Pizza</h3>
        <p>₹290</p>
    </div>

    <div class="food-card">
        <img src="img/fries.jpg" alt="French Fries">
        <h3>French Fries</h3>
        <p>₹120</p>
    </div>

    <div class="food-card">
        <img src="img/burger.jpg" alt="Classic Burger">
        <h3>Classic Burger</h3>
        <p>₹200</p>
    </div>

    <div class="food-card">
        <img src="img/pasta.jpg" alt="White Sauce Pasta">
        <h3>White Sauce Pasta</h3>
        <p>₹240</p>
    </div>

    <div class="food-card">
        <img src="img/salad.jpg" alt="Fresh Garden Salad">
        <h3>Fresh Garden Salad</h3>
        <p>₹150</p>
    </div>

    <div class="food-card">
        <img src="img/donut.jpg" alt="Chocolate Donut">
        <h3>Chocolate Donut</h3>
        <p>₹100</p>
    </div>

    <div class="food-card">
        <img src="img/icecream.jpg" alt="Ice Cream">
        <h3>Ice Cream</h3>
        <p>₹90</p>
    </div>

</section>

<footer>
    <p>© 2026 The Hungry Palette. All Rights Reserved.</p>
    <p>Designed by Gopikha Sri</p>
</footer>

</body>
</html>
```
administration.html
```
html
<!DOCTYPE html>
<html>
<head>
    <title>Administration - The Hungry Palette</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Navigation Bar -->
    <nav>
        <h2>The Hungry Palette</h2>
        <ul>
            <li><a href="index.html">Home</a></li>
            <li><a href="menu.html">Menu</a></li>
            <li><a href="administration.html">Administration</a></li>
            <li><a href="contact.html">Contact Us</a></li>
        </ul>
    </nav>

    <!-- Page Heading -->
    <section class="page-header">
        <h1>Our Administration</h1>
        <p>Meet the team behind The Hungry Palette</p>
    </section>

    <!-- Administration Team -->
    <section class="admin-container">

        <div class="admin-card">
            <img src="img/team 1.jpg" alt="Arjun Kumar">
            <h3>Arjun Kumar</h3>
            <p>Managing Director</p>
        </div>

        <div class="admin-card">
            <img src="img/team 2.jpg" alt="Priya Sharma">
            <h3>Priya Sharma</h3>
            <p>Restaurant Manager</p>
        </div>

        <div class="admin-card">
            <img src="img/team 3.jpg" alt="Rahul Verma">
            <h3>Rahul Verma</h3>
            <p>Head Chef</p>
        </div>

        <div class="admin-card">
            <img src="img/team 4.jpg" alt="Ananya Rao">
            <h3>Ananya Rao</h3>
            <p>Human Resources Manager</p>
        </div>

        <div class="admin-card">
            <img src="img/team 5.jpg" alt="Vikram Singh">
            <h3>Vikram Singh</h3>
            <p>Marketing Manager</p>
        </div>

        <div class="admin-card">
            <img src="img/team 6.jpg" alt="Meera Nair">
            <h3>Meera Nair</h3>
            <p>Customer Relations Manager</p>
        </div>

    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 The Hungry Palette | Designed by Gopikha Sri</p>
    </footer>

</body>
</html>
```
contact.html
```
html
<!DOCTYPE html>
<html>
<head>
    <title>Contact Us - The Hungry Palette</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Navigation Bar -->
    <nav>
        <h2>The Hungry Palette</h2>
        <ul>
            <li><a href="index.html">Home</a></li>
            <li><a href="menu.html">Menu</a></li>
            <li><a href="administration.html">Administration</a></li>
            <li><a href="contact.html">Contact Us</a></li>
        </ul>
    </nav>

    <!-- Page Heading -->
    <section class="page-header">
        <h1>Contact Us</h1>
        <p>We would love to hear from you!</p>
    </section>

    <!-- Contact Details -->
    <section class="contact-container">

        <div class="contact-card">
            <h2>Our Address</h2>
            <p>The Hungry Palette</p>
            <p>Anna Nagar, Chennai, Tamil Nadu, India</p>
        </div>

        <div class="contact-card">
            <h2>Phone Number</h2>
            <p>+91 98765 43210</p>
        </div>

        <div class="contact-card">
            <h2>Email Address</h2>
            <p>hungrypalette@example.com</p>
        </div>

    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 The Hungry Palette | Designed by Gopikha Sri</p>
    </footer>

</body>
</html>
```



# OUTPUT:
<img width="1907" height="862" alt="image" src="https://github.com/user-attachments/assets/02573a99-de97-4590-b437-eeb9b11b54b2" />
<img width="1917" height="933" alt="image" src="https://github.com/user-attachments/assets/12e8f130-fd32-4284-bbce-b5176afefa27" />
<img width="1902" height="867" alt="image" src="https://github.com/user-attachments/assets/7a2695c9-3c20-4075-8a24-6ce2ef455f62" />
<img width="1916" height="836" alt="image" src="https://github.com/user-attachments/assets/fe59fc38-be5f-45a4-91c8-f11cee21f30e" />


# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.

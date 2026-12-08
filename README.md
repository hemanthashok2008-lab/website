# Ex.05 Restaurant Website
# Date:08-12-2026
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
    <html>
        <head>
            <style>
                .h1{
                    display:flex;
                    justify-content:center;
                    color:darkgreen;
                    font-size: 25px
                }
                h1{
                    font-size: 40px;
                    font-weight: bolder;
                }
                body{
                    background-color:gainsboro;
                    padding: 15px;

            }
            .flexdirection{
                display: flex;
                flex-direction: row;
                gap: 15px;
                justify-content: center;
                
            }
            h2{
                font-weight: 1000px;
                font-style:italic;

            }
            .navbar{
                background-color: black;
                color: white;
                height: 60px;
                width: 90%;
                border-radius: 20px;
                align-items: center;
                margin: 25px auto;
                justify-content: space-around;
                padding: 20px;

            }
            .nav1{
                background-image:url("banner.png.png");
                background-size: cover;
                color: white;
                height: 140px;
                width: 90%;
                border-radius: 20px;
                align-items: center;
                margin: auto;
                justify-content: space-around;
                padding: 15px;
                color:whitesmoke
            }
            
            
            .a{
                color: aliceblue;
                font-size: larger;
                margin:auto;
                padding: 90px;
                justify-content: center;
            }
            .flexcard{
                display: flex;
                flex-direction:column;
                background-color: bisque;
                border-radius: 20px;
                padding: 15px;
                height: 500px;
                width: 300px;
                align-items: center;
                margin: 25px;
                
                
            }
            pre{
                font-size: larger;
                font-weight: 200;
            }
            .img{
                padding: auto;
            }
        </style>
        <body>
            <div class="h1">
            <img src="C:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-19 194150.png" height="100px" width="100px"><br>
            <h1>LITTLE LEMON</h1><br><br>
            </div>
            <nav class="navbar" >
                
                <a href="" class="a">Home</a>
                <a href="menu.html" class="a">MENU</a>
                <a href="" class="a">Administration</a>
                <a href="" class="a">Contact us</a>
                
                
            </nav>
            <nav class="nav1">
               <h1><b>30% off this weekend</b></h1>
               <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et congue massa, eu fringilla mauris. Fusce dapibus vehicula ex at ultrices. Duis at varius ligula. Integer pulvinar tempus quam, et consequat nulla viverra in. Nullam ut tortor magna. Nulla eget placerat leo. Nunc eu finibus magna, sed vulputate magna.</p>
            </nav>
        </body>
            <div class="flexdirection">
            <div class="flexcard">
            <h2><u>OUR NEW MENU</u></h2>
            <br>
            <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-19 201957.png" width="250px">
            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et congue massa, eu fringilla mauris. Fusce dapibus vehicula ex at ultrices. Duis at varius ligula. Integer pulvinar tempus quam, et consequat nulla viverra in. Nullam ut tortor magna. Nulla eget placerat leo. Nunc eu finibus magna, sed vulputate magna.</p>
            <a href="">see our new menu</a>
            </div>
            <div class="flexcard">
                <h2><u>BOOK A TABLE</u></h2><br>
                <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-25 094545.png" width="250px">
                <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et congue massa, eu fringilla mauris. Fusce dapibus vehicula ex at ultrices. Duis at varius ligula. Integer pulvinar tempus quam, et consequat nulla viverra in. Nullam ut tortor magna. Nulla eget placerat leo. Nunc eu finibus magna, sed vulputate magna.</p>
                <a href="">book your table now</a>
            </div>
            <div class="flexcard">
                <h2><u>OPENING HOURS</u></h2><br>
                <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-25 100318.png" width="250px">
                <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et congue massa, eu fringilla mauris. Fusce dapibus vehicula ex at ultrices.</p>
    <pre>Mon - Fri: 2pm - 10pm
    Sat: 2pm - 11pm
    Sun: 2pm - 9pm</pre>
            </div>
            </div>
            <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-25 140053.png" class="img">
            
    </head>
    </html>

    <html>
    <head>
        <style>
            .flexdirection{
                display: flex;
                flex-direction: row;
                gap: 15px;
                justify-content: center;
                
            }
             .flexcard{
                display: flex;
                flex-direction:column;
                background-color: bisque;
                border-radius: 20px;
                padding: 15px;
                height: 500px;
                width: 350px;
                align-items: center;
                margin: 25px;
                
                
            }
            h1{
                font-style: italic;
            }
        </style>
        <body>
            <div class="flexdirection">
                <div class="flexcard">
                    <h1><b><u>BIRYANI</u></b></h1>
                    <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-25 141311.png" height="250px" width="250px">
                    <p>Biryani is one of the most delicious and popular dishes in India. It is made with aromatic basmati rice, special spices, and chicken, mutton, or vegetables. Biryani is famous for its rich taste, wonderful aroma, and unique flavour. There are many varieties of biryani, such as chicken biryani, mutton biryani, and vegetable biryani. It is usually served with onion raita, brinjal curry, or boiled eggs. Biryani is enjoyed by people of all ages and is a favourite dish for many food lovers. For many people, biryani is not just a food but an emotion!</p>
                </div>
                <div class="flexcard">
                    <h1><b><u>VEG FRIED RICE</u></b></h1>
                    <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-25 193850.png" height="200px" width="250px">
                    <p>Veg Fried Rice is a delicious and flavourful Indo-Chinese dish prepared with cooked rice, fresh vegetables, and aromatic spices. It contains carrots, beans, green peas, spring onions, and capsicum, stir-fried with sauces and seasonings. Its combination of colourful vegetables, rich flavour, and soft rice makes it a perfect choice for lunch or dinner.</p>
                </div>
                <div class="flexcard">
                    <h1><b><u>PAROTTA</u></b></h1>
                    <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-25 194837.png" height="200px" width="250px">
                    <p>Parotta is a popular and delicious South Indian layered flatbread made from refined flour. It is prepared by stretching, folding, and cooking the dough until it becomes soft, flaky, and golden brown. It is best enjoyed hot with spicy chicken curry, mutton gravy, or vegetable kurma. Its crispy outer layers and soft texture make it a favourite among food lovers.</p>
                </div>
            </div>
            <div class="flexdirection">
                <div class="flexcard">
                    <h1><b><u>GOBI MANCHURIAN</u></b></h1>
                    <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-25 195630.png" height="200px" width="250px">
                    <p>Gobi Manchurian is a popular Indo‑Chinese dish made by batter‑coating and frying cauliflower florets, then tossing them in a sweet, spicy, and tangy Manchurian sauce prepared with soy sauce, tomato ketchup, chilli sauce, ginger, garlic, and spring onions.</p>
                </div>
                <div class="flexcard">
                    <h1><b><u>IDLY</u></b></h1>
                    <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-25 200322.png" height="200px" width="250px">
                    <p>Idly is a popular and traditional South Indian breakfast dish made from fermented rice and urad dal batter. It is soft, fluffy, light, and easy to digest. Idly is usually served hot with delicious coconut chutney, tomato chutney, and sambar. It is a healthy and nutritious food that is enjoyed by people of all ages. Its simple taste and soft texture make it one of the most loved dishes in South India.</p>
                </div>
                <div class="flexcard">
                    <h1><b><u>DOSA</u></b></h1>
                    <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-25 200431.png" height="200px" width="250px">
                    <p>Dosa is a popular and delicious South Indian dish made from fermented rice and urad dal batter. It is prepared by spreading the batter thinly on a hot pan and cooking it until it becomes crispy and golden brown. Dosa is usually served hot with coconut chutney, tomato chutney, and tasty sambar. It comes in different varieties, such as plain dosa, masala dosa, onion dosa, and ghee dosa. Its crispy texture and delicious taste make it a favourite breakfast and dinner choice for many people.</p>
                </div>
            </div>
            <div class="flexdirection">
                <div class="flexcard">
                    <h1><b><u>PONGAL</u></b></h1>
                    <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-25 200808.png" height="200px" width="250px">
                    <p>Pongal is a traditional and delicious South Indian dish made with rice, moong dal, ghee, and mild spices. It is cooked until soft and creamy, giving it a rich and comforting taste. Pongal is usually served hot with coconut chutney, sambar, and crispy vada. The dish is commonly enjoyed for breakfast and is especially popular during the Pongal festival. Its delicious flavour, soft texture, and nutritious ingredients make it a favourite among South Indian food lovers.</p>
                </div>
                <div class="flexcard">
                    <h1><b><u>CHICKEN SOUP</u></b></h1>
                    <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-25 201105.png" height="200px" width="250px">
                    <p>Chicken soup is a delicious and comforting dish prepared using tender chicken pieces, fresh vegetables, herbs, and aromatic spices. It has a warm, flavourful broth with a rich and savoury taste. Chicken soup is often served as a starter or enjoyed as a light meal. It is loved for its soothing flavour and nourishing ingredients. Served hot, it is a perfect dish for anyone who enjoys a tasty and comforting soup.</p>
                </div>
                <div class="flexcard">
                    <h1><b><u>GRILL CHICKEN</u></b></h1>
                    <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-25 201359.png" height="200px" width="250px">
                    <p>Grilled chicken is a delicious and flavourful dish made with tender chicken pieces marinated in a special blend of spices, herbs, lemon juice, and sauces. It is cooked on a grill until the outside becomes perfectly roasted while the inside remains juicy and tender. Grilled chicken is known for its smoky aroma, spicy taste, and attractive appearance. It is usually served with mayonnaise, mint chutney, and fresh vegetables. It is a popular choice for lunch, dinner, and special occasions, especially among chicken lovers.</p>
                </div>
            </div>
            <div class="flexdirection">
                <div class="flexcard">
                    <h1><b><u>CHICKEN TANDOORI</u></b></h1>
                    <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-25 201622.png" height="200px" width="250px">
                    <p>Chicken Tandoori is a famous North Indian dish made with chicken marinated in thick curd, ginger-garlic paste, lemon juice, and a special blend of Indian spices. It is traditionally cooked in a clay oven called a tandoor, giving it a smoky aroma and a delicious roasted flavour. The chicken develops a beautiful reddish colour with a crispy outer layer and juicy, tender inside. It is usually served hot with mint chutney, onion rings, and lemon slices. Its rich taste and spicy flavour make it a favourite among non-vegetarian food lovers.</p>
                    </div>
                <div class="flexcard">
                    <h1><b><u>OMELETEE</u></b></h1>
                    <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-25 202244.png" height="250px" width="250px">
                    <p>Omelette is a simple, tasty, and popular dish made by beating fresh eggs with salt, pepper, onions, green chillies, and other spices. The mixture is poured into a hot pan and cooked until it becomes soft and golden brown. It can also be prepared with tomatoes, coriander leaves, cheese, and vegetables for extra flavour. Omelette is usually served hot with bread, chapati, or dosa. Its delicious taste and easy preparation make it a favourite breakfast and snack option for many people.</p>
                </div>
                <div class="flexcard">
                    <h1><b><u>PANEER 65</u></b></h1>
                    <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-25 143413.png"  height="170px" width="250px">
                    <p>Paneer 65 is a delicious and crispy Indian starter made with fresh paneer cubes coated in a spicy masala batter and deep-fried until golden. It is tossed with aromatic spices, curry leaves, green chillies, and herbs. Its crispy texture and spicy flavour make it a perfect snack for all food lovers.</p>
                </div>
            </div>
        </body>

# OUTPUT:
<img width="1917" height="1077" alt="Screenshot 2026-12-08 132912" src="https://github.com/user-attachments/assets/37971e06-5ea3-4489-b3aa-1814d44f7c6e" />
<img width="1913" height="1077" alt="Screenshot 2026-12-08 132944" src="https://github.com/user-attachments/assets/0036903f-3fd6-4a6c-a46c-5b8237fa3760" />
<img width="1912" height="1072" alt="Screenshot 2026-12-08 133011" src="https://github.com/user-attachments/assets/37e3b316-379a-4044-9197-1343b2ac6818" />
<img width="1917" height="1078" alt="Screenshot 2026-12-08 133041" src="https://github.com/user-attachments/assets/52758652-443e-476b-8e5a-9b29e1fc7f24" />
<img width="1917" height="1078" alt="Screenshot 2026-12-08 133052" src="https://github.com/user-attachments/assets/d77f110d-76bf-4d37-ab2b-560670a590bc" />
<img width="1917" height="1077" alt="Screenshot 2026-12-08 133107" src="https://github.com/user-attachments/assets/b74ebbeb-eea4-4735-9de4-ee6c1a562610" />




# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.

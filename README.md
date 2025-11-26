# Ex04 Places Around Me
## Date: 26.11.2025
## Name: RANJANI K
## Reg no:212224230220
## AIM
To develop a website to display details about the places around my house.

## DESIGN STEPS

### STEP 1
Create a Django admin interface.

### STEP 2
Download your city map from Google.

### STEP 3
Using ```<map>``` tag name the map.

### STEP 4
Create clickable regions in the image using ```<area>``` tag.

### STEP 5
Write HTML programs for all the regions identified.

### STEP 6
Execute the programs and publish them.

## CODE
```
<!DOCTYPE html>
<html>
<head>
    <title>SIVAKASI</title>
    <style>
        body {
            background-color: #1b1f23;
            font-family: Arial, sans-serif;
        }
        .container {
            width: 90%;
            margin: auto;
            background: white;
            padding: 20px;
            border: 3px solid black;
        }
        h1 {
            text-align: center;
            color: darkred;
            font-size: 40px;
        }
        h3 {
            text-align: center;
            color: #d48a00;
            font-size: 20px;
            margin-top: -10px;
        }
        .section-title {
            font-size: 35px;
            font-weight: bold;
            text-align: center;
            padding-top: 20px;
        }
        .sub-title {
            text-align: center;
            font-size: 20px;
            font-weight: bold;
        }
        .block {
            background-color: #fff8d6;
            padding: 20px;
            border-top: 4px solid;
            margin-top: 40px;
        }
        .para {
            font-size: 22px;
            text-align: justify;
            line-height: 1.6;
            padding: 10px;
        }
    </style>
</head>

<body>
    <div class="container">

        <h1>SIVAKASI</h1>
        <h3>RANJANI K (212224230220)</h3>

        <center>
            <img src="sivakasi_map.png" usemap="#citymap" width="100%" height="550">

            <map name="citymap">
                <area shape="circle" coords="1100,300,100" href="#fireworks" title="Fireworks Industry">
                <area shape="circle" coords="950,400,50" href="#temple" title="Kaliswari Temple">
                <area shape="rect" coords="800,500,1200,580" href="#bazaar" title="Sivakasi Bazaar">
                <area shape="circle" coords="600,250,80" href="#paper" title="Paper Industry">
            </map>
        </center>

        <!-- FIREWORKS SECTION -->
        <div class="block" id="fireworks" style="border-color: orange;">
            <div class="section-title" style="color:red;">FIREWORKS INDUSTRY</div>
            <div class="sub-title" style="color:orange;">SIVAKASI SPECIALITY</div>
            <hr style="border:2px solid orange;">
            <p class="para">
                Sivakasi is renowned for its vibrant fireworks industry, which accounts for a major
                share of India's firecracker production. The town has over 8,000 production units and 
                provides employment to thousands of workers. The industry plays a key role in local and 
                national festivals, especially Diwali. Despite facing challenges from environmental 
                concerns and safety regulations, it remains a crucial part of Sivakasi's economy and identity.
            </p>
        </div>

        <!-- BAZAAR SECTION -->
        <div class="block" id="bazaar" style="border-color: blue;">
            <div class="section-title" style="color:darkblue;">SIVAKASI BAZAAR</div>
            <div class="sub-title" style="color:black;">COMMERCIAL HUB</div>
            <hr style="border:2px solid blue;">
            <p class="para">
                Sivakasi Bazaar is the bustling heart of the town’s trade and commerce. From printing 
                materials to firecracker supplies, the market offers a wide variety of goods. It’s not 
                only a shopping destination but also a cultural melting pot, reflecting the entrepreneurial 
                spirit of the town.
            </p>
        </div>

        <!-- PAPER INDUSTRY SECTION -->
        <div class="block" id="paper" style="border-color: green;">
            <div class="section-title" style="color:darkgreen;">PAPER INDUSTRY</div>
            <div class="sub-title" style="color:seagreen;">PRINTING POWERHOUSE</div>
            <hr style="border:2px solid green;">
            <p class="para" style="font-family: 'Courier New';">
                The paper and printing industry in Sivakasi is a significant economic driver. Known as 
                India’s printing capital, it produces a wide range of printed materials including matchbox 
                labels, wedding cards, and packaging. Modern technology and traditional craftsmanship 
                blend here to create a thriving industrial ecosystem.
            </p>
        </div>

    </div>
</body>
</html>

```

## OUTPUT

<img width="1784" height="990" alt="Screenshot 2025-11-26 215610" src="https://github.com/user-attachments/assets/ad497d06-136b-476c-965b-60134b85b845" />

<img width="1156" height="698" alt="Screenshot 2025-11-26 181551" src="https://github.com/user-attachments/assets/4fdf8424-c361-43b8-bffd-62094e410f2c" />
<img width="1143" height="357" alt="Screenshot 2025-11-26 181608" src="https://github.com/user-attachments/assets/9048d048-92a6-49d0-8793-619786f89a2d" />

## RESULT
The program for implementing image maps using HTML is executed successfully.





## RESULT
The program for implementing image maps using HTML is executed successfully.

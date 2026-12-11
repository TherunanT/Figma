# Ex09 Event Registration Web Application
## Date: 11-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:

```
Android Compact-1

index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="sec-logo" src="img/sec-logo-1.png" />
<img class="sec-logo-small" src="img/sec-logo-small-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >LOG IN</div>
<div class="div" ></div>
<div class="text-wrapper-2" >REGISTER</div></div>
</body>
</html>

globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold", "weight": "800", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-ExtraBold";
  src: local("Inter-ExtraBold");
}

style.css

.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .sec-logo {
  position: absolute;
  top: 68px;
  left: 18px;
  width: 376px;
  height: 76px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.android-compact .sec-logo-small {
  position: absolute;
  top: 237px;
  left: 91px;
  width: 230px;
  height: 222px;
  aspect-ratio: 1.04;
  object-fit: cover;
}

.android-compact .rectangle {
  top: 552px;
  position: absolute;
  left: 91px;
  width: 230px;
  height: 69px;
  background-color: #ff8800;
  border-radius: 50px;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 565px;
  left: 146px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .div {
  top: 683px;
  position: absolute;
  left: 91px;
  width: 230px;
  height: 69px;
  background-color: #ff8800;
  border-radius: 50px;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 696px;
  left: 117px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}


Android Compact-2

index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><div class="text-wrapper" >ARTSCAPE</div>
<div class="art-creativity-fest" >Art &amp; Creativity Fest</div>
<div class="div" >Events:</div>
<div class="painting-pencil" >Painting<br/>Pencil Sketching<br/>Photography<br/>Origami<br/>Poster Designing<br/>Craft Making</div></div>
</body>
</html>

globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold", "weight": "800", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-ExtraBold";
  src: local("Inter-ExtraBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-SemiBold";
  src: local("Inter-SemiBold");
}

style.css

.android-compact {
  background-color: #f8a4a4;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  display: flex;
  flex-direction: column;
}

.android-compact .text-wrapper {
  margin-left: 38px;
  width: 334px;
  height: 73px;
  margin-top: 90px;
  -webkit-text-stroke: 1px #000000;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #b70de2;
  font-size: 60px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .art-creativity-fest {
  margin-left: 41px;
  width: 329px;
  height: 40px;
  margin-top: 24px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #188042;
  font-size: 33px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .div {
  margin-left: 41px;
  width: 117px;
  height: 39px;
  margin-top: 80px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #d50f0f;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .painting-pencil {
  margin-left: 31px;
  width: 313px;
  height: 360px;
  margin-top: 50px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #092482;
  font-size: 32px;
  letter-spacing: 0;
  line-height: 60px;
}

Android Compact-3

index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><div class="text-wrapper" >ARTSCAPE 2026</div>
<div class="div" >EVENT REGISTRATION FORM</div>
<p class="element-full-name-gender" >1. Full Name<br/>2. Gender<br/>3. Age<br/>4. Register Number<br/>5. Mobile Number<br/>6. Email ID<br/>7. Select Your Event</p>
<div class="rectangle" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="rectangle-7" ></div>
<div class="rectangle-8" ></div>
<div class="text-wrapper-2" >CONTACT:</div>
<div class="text-wrapper-3" >saveethaengineeringcollege@gmail.com</div>
<div class="text-wrapper-4" >1234567890</div></div>
</body>
</html>

globals.css


@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
    -webkit-font-smoothing: antialiased;
    box-sizing: border-box;
}
html,
body {
    margin: 0px;
    min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
    outline: 2px solid #4a90e2 !important;
    outline: -webkit-focus-ring-color auto 5px !important;
}
a {
    text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold", "weight": "800", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
    font-family: "Inter-ExtraBold";
    src: local("Inter-ExtraBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
    font-family: "Inter-Bold";
    src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
    font-family: "Inter-SemiBold";
    src: local("Inter-SemiBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
    font-family: "Inter-Regular";
    src: local("Inter-Regular");
}

style.css

.android-compact {
  background-color: #e08be8;
  overflow: hidden;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 46px;
  left: 77px;
  -webkit-text-stroke: 1px #000000;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: var(--iris-100);
  font-size: 32px;
  letter-spacing: 0;
  line-height: 60px;
  white-space: nowrap;
}

.android-compact .div {
  position: absolute;
  top: 107px;
  left: 42px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: 60px;
  white-space: nowrap;
}

.android-compact .element-full-name-gender {
  position: absolute;
  top: 180px;
  left: 54px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: 80px;
}

.android-compact .rectangle {
  position: absolute;
  top: 241px;
  left: 78px;
  width: 270px;
  height: 30px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-2 {
  position: absolute;
  top: 324px;
  left: 78px;
  width: 270px;
  height: 30px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-3 {
  position: absolute;
  top: 407px;
  left: 78px;
  width: 270px;
  height: 30px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-4 {
  position: absolute;
  top: 490px;
  left: 78px;
  width: 270px;
  height: 30px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-5 {
  position: absolute;
  top: 573px;
  left: 78px;
  width: 270px;
  height: 30px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-6 {
  position: absolute;
  top: 647px;
  left: 78px;
  width: 270px;
  height: 30px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-7 {
  position: absolute;
  top: 730px;
  left: 78px;
  width: 270px;
  height: 30px;
  background-color: #d9d9d9;
}

.android-compact .rectangle-8 {
  position: absolute;
  top: 774px;
  left: 0;
  width: 412px;
  height: 143px;
  background-color: #7fd993;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 759px;
  left: 164px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: 80px;
  white-space: nowrap;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 806px;
  left: 15px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 20px;
  text-align: center;
  letter-spacing: 0;
  line-height: 80px;
  white-space: nowrap;
}

.android-compact .text-wrapper-4 {
  position: absolute;
  top: 844px;
  left: 145px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 20px;
  text-align: center;
  letter-spacing: 0;
  line-height: 80px;
  white-space: nowrap;
}

```


## OUTPUT:

<img width="1920" height="1080" alt="Screenshot (185)" src="https://github.com/user-attachments/assets/5d1b2854-3f6f-4407-88e2-d668de36588e" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.

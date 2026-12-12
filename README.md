# Ex09 Event Registration Web Application
## Date:12/12/2026
## REG NO:26019132

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
## HOME
# html
```
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="element-home-iphone" ><div class="status-bar" ><div class="text-wrapper" >9:41</div>
<img class="system-indicators" src="img/system-indicators.svg" />
<div class="dynamic-island" ></div></div>
<div class="brand-header" ><div class="festival-mark" ><div class="bolt-icon" ><img class="vector" src="img/image.svg" /></div></div>
<img class="logo" src="img/logo-1.png" /></div>
<div class="home-content" ><div class="festival-hero" ><img class="hero-photo" src="img/hero-photo.png" />
<div class="photo-contrast" ></div>
<div class="festival-series" ><div class="INTERCOLLEGIATE" >INTERCOLLEGIATE&nbsp;&nbsp;/&nbsp;&nbsp;2026</div></div>
<div class="hero-headline" ><div class="div" >WELCOME TO</div>
<div class="SPORTS-FEST" >SPORTS FEST<br/>2026</div>
<p class="p" >Play with Passion, Win with Pride</p></div></div>
<div class="festival" ><div class="festival-dates" ><div class="events-icon" ><img class="img" src="img/vector-3.svg" />
<img class="vector-2" src="img/vector-4.svg" /></div>
<div class="text-wrapper-2" >16–18 OCTOBER 2026</div></div>
<p class="text-wrapper-3" >Three days of intercollegiate competition. Bring your team, represent your college, and play for the podium.</p></div>
<div class="sports-categories" ><div class="sports-section" ><div class="text-wrapper-4" >THE LINEUP</div>
<div class="view-all-events" ><div class="text-wrapper-5" >VIEW EVENTS</div>
<div class="arrow-icon" ><img class="vector-3" src="img/vector-15.svg" /></div></div></div>
<div class="five-sports" ><div class="div-2" ><div class="sport-tile" ><div class="div-3" ><img class="vector-4" src="img/vector-6.svg" />
<img class="vector-5" src="img/vector-2.svg" /></div></div>
<div class="text-wrapper-6" >Football</div></div>
<div class="div-2" ><div class="sport-tile" ><div class="div-3" ><img class="vector-6" src="img/vector-11.svg" />
<img class="vector-7" src="img/vector-14.svg" /></div></div>
<div class="text-wrapper-6" >Cricket</div></div>
<div class="div-2" ><div class="sport-tile" ><div class="div-3" ><img class="vector-4" src="img/vector-5.svg" />
<img class="vector-4" src="img/vector-9.svg" /></div></div>
<div class="text-wrapper-6" >Basketball</div></div>
<div class="div-2" ><div class="sport-tile" ><div class="div-3" ><img class="vector-4" src="img/vector-13.svg" />
<img class="vector-8" src="img/vector-7.svg" /></div></div>
<div class="text-wrapper-6" >Volleyball</div></div>
<div class="div-2" ><div class="sport-tile" ><div class="div-3" ><img class="vector-9" src="img/vector-18.svg" />
<img class="vector-10" src="img/vector-8.svg" /></div></div>
<div class="text-wrapper-6" >Athletics</div></div></div></div>
<div class="festival-at-a-glance" ><div class="div-4" ><div class="text-wrapper-7" >05</div>
<div class="text-wrapper-8" >SPORTS</div></div>
<div class="div-4" ><div class="text-wrapper-7" >03</div>
<div class="text-wrapper-8" >DAYS</div></div>
<div class="div-4" ><div class="text-wrapper-7" >01</div>
<div class="text-wrapper-8" >FESTIVAL</div></div></div>
<div class="REGISTER-NOW" ><div class="text-wrapper-9" >REGISTER NOW</div>
<div class="vector-wrapper" ><img class="vector-11" src="img/vector-17.svg" /></div></div></div>
<div class="tab-bar" ><div class="tabs" ><div class="div-5" ><div class="tab-icon" ><div class="div-6" ><img class="vector-12" src="img/vector-10.svg" /></div></div>
<div class="text-wrapper-10" >Home</div></div>
<div class="div-5" ><div class="div-wrapper" ><div class="div-6" ><img class="vector-13" src="img/vector-12.svg" />
<img class="vector-12" src="img/vector-16.svg" /></div></div>
<div class="text-wrapper-11" >Events</div></div>
<div class="div-5" ><div class="div-wrapper" ><div class="div-6" ><img class="vector-14" src="img/vector.svg" /></div></div>
<div class="text-wrapper-11" >Register</div></div></div>
<div class="home-indicator-area" ><div class="home-indicator" ></div></div></div></div>
</body>
</html>
```
```
#css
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Barlow Condensed-Black", "weight": "900", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Barlow Condensed-Black";
  src: local("Barlow Condensed-Black");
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Medium";
  src: local("Inter-Medium");
}
.element-home-iphone {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  align-items: flex-start;
  position: relative;
  background-color: #ffffff;
  overflow: hidden;
}

.element-home-iphone .status-bar {
  display: flex;
  height: 46px;
  align-items: center;
  justify-content: space-between;
  padding: 0px 20px;
  position: relative;
  align-self: stretch;
  width: 100%;
}

.element-home-iphone .text-wrapper {
  position: relative;
  width: fit-content;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #101c35;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.element-home-iphone .system-indicators {
  position: relative;
  flex: 0 0 auto;
}

.element-home-iphone .dynamic-island {
  position: absolute;
  top: 10px;
  left: 144px;
  width: 104px;
  height: 25px;
  background-color: #080b10;
  border-radius: 14px;
}

.element-home-iphone .brand-header {
  display: inline-flex;
  height: 60px;
  align-items: center;
  gap: 12px;
  padding: 0px 20px;
  position: relative;
  margin-right: -12px;
}

.element-home-iphone .festival-mark {
  display: flex;
  width: 35px;
  height: 35px;
  align-items: center;
  justify-content: center;
  position: relative;
  background-color: #ff6b24;
  border-radius: 9px;
  overflow: hidden;
}

.element-home-iphone .bolt-icon {
  position: relative;
  width: 24px;
  height: 24px;
}

.element-home-iphone .vector {
  position: absolute;
  width: 83.33%;
  height: 91.67%;
  top: 8.33%;
  left: 16.67%;
}

.element-home-iphone .logo {
  position: relative;
  width: 318px;
  height: 36px;
  aspect-ratio: 8.88;
  object-fit: cover;
}

.element-home-iphone .home-content {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 15px;
  padding: 6px 20px 14px;
  position: relative;
  flex: 1;
  align-self: stretch;
  width: 100%;
  flex-grow: 1;
}

.element-home-iphone .festival-hero {
  position: relative;
  align-self: stretch;
  width: 100%;
  height: 323px;
  background-color: #101c35;
  border-radius: 19px;
  overflow: hidden;
}

.element-home-iphone .hero-photo {
  position: absolute;
  top: 0;
  left: 0;
  width: 353px;
  height: 323px;
  object-fit: cover;
}

.element-home-iphone .photo-contrast {
  position: absolute;
  top: 0;
  left: 0;
  width: 353px;
  height: 323px;
  background: linear-gradient(
    180deg,
    rgba(16, 28, 53, 0.23) 0%,
    rgba(16, 28, 53, 0.16) 35%,
    rgba(16, 28, 53, 0.77) 69%,
    rgba(16, 28, 53, 1) 100%
  );
}

.element-home-iphone .festival-series {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 9px;
  position: absolute;
  top: 17px;
  left: 18px;
  background-color: #ff6b24;
  border-radius: 5px;
  overflow: hidden;
}

.element-home-iphone .INTERCOLLEGIATE {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #101c35;
  font-size: 10px;
  letter-spacing: 1.1px;
  line-height: 12px;
  white-space: nowrap;
}

.element-home-iphone .hero-headline {
  display: flex;
  flex-direction: column;
  width: 315px;
  align-items: flex-start;
  gap: 6px;
  position: absolute;
  top: 159px;
  left: 18px;
}

.element-home-iphone .div {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 16px;
  letter-spacing: 2.2px;
  line-height: 19px;
  white-space: nowrap;
}

.element-home-iphone .SPORTS-FEST {
  position: relative;
  align-self: stretch;
  font-family: "Barlow Condensed-Black", Helvetica;
  font-weight: 900;
  color: #ffffff;
  font-size: 58px;
  letter-spacing: 0.25px;
  line-height: 49px;
}

.element-home-iphone .p {
  position: relative;
  width: fit-content;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #ffffff;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 19px;
  white-space: nowrap;
}

.element-home-iphone .festival {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 7px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.element-home-iphone .festival-dates {
  display: flex;
  align-items: center;
  gap: 7px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.element-home-iphone .events-icon {
  position: relative;
  width: 15px;
  height: 15px;
}

.element-home-iphone .img {
  position: absolute;
  width: 93.33%;
  height: 85.00%;
  top: 15.00%;
  left: 6.67%;
}

.element-home-iphone .vector-2 {
  position: absolute;
  width: 93.33%;
  height: 93.33%;
  top: 6.67%;
  left: 6.67%;
}

.element-home-iphone .text-wrapper-2 {
  position: relative;
  width: fit-content;
  margin-top: -0.5px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #a63b0b;
  font-size: 11px;
  letter-spacing: 1.25px;
  line-height: 14px;
  white-space: nowrap;
}

.element-home-iphone .text-wrapper-3 {
  position: relative;
  align-self: stretch;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #536178;
  font-size: 13px;
  letter-spacing: 0;
  line-height: 19px;
}

.element-home-iphone .sports-categories {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 8px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.element-home-iphone .sports-section {
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.element-home-iphone .text-wrapper-4 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Barlow Condensed-Black", Helvetica;
  font-weight: 900;
  color: #101c35;
  font-size: 29px;
  letter-spacing: 0.35px;
  line-height: 29px;
  white-space: nowrap;
}

.element-home-iphone .view-all-events {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  position: relative;
  flex: 0 0 auto;
}

.element-home-iphone .text-wrapper-5 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #a63b0b;
  font-size: 10px;
  letter-spacing: 0.65px;
  line-height: 14px;
  white-space: nowrap;
}

.element-home-iphone .arrow-icon {
  position: relative;
  width: 14px;
  height: 14px;
}

.element-home-iphone .vector-3 {
  position: absolute;
  width: 89.58%;
  height: 81.25%;
  top: 18.75%;
  left: 10.42%;
}

.element-home-iphone .five-sports {
  display: flex;
  align-items: center;
  gap: 5px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.element-home-iphone .div-2 {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 5px;
  position: relative;
  flex: 1;
  flex-grow: 1;
}

.element-home-iphone .sport-tile {
  display: flex;
  width: 52px;
  height: 43px;
  align-items: center;
  justify-content: center;
  position: relative;
  background-color: #f5f7fa;
  border-radius: 11px;
  overflow: hidden;
}

.element-home-iphone .div-3 {
  position: relative;
  width: 22px;
  height: 22px;
}

.element-home-iphone .vector-4 {
  position: absolute;
  width: 91.25%;
  height: 91.25%;
  top: 8.75%;
  left: 8.75%;
}

.element-home-iphone .vector-5 {
  position: absolute;
  width: 89.17%;
  height: 91.25%;
  top: 8.75%;
  left: 10.83%;
}

.element-home-iphone .text-wrapper-6 {
  position: relative;
  width: fit-content;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #101c35;
  font-size: 10px;
  letter-spacing: 0;
  line-height: 13px;
  white-space: nowrap;
}

.element-home-iphone .vector-6 {
  position: absolute;
  width: 78.75%;
  height: 82.92%;
  top: 17.08%;
  left: 21.25%;
}

.element-home-iphone .vector-7 {
  position: absolute;
  width: 89.17%;
  height: 85.00%;
  top: 15.00%;
  left: 10.83%;
}

.element-home-iphone .vector-8 {
  position: absolute;
  width: 87.08%;
  height: 91.25%;
  top: 8.75%;
  left: 12.92%;
}

.element-home-iphone .vector-9 {
  position: absolute;
  width: 47.50%;
  height: 93.33%;
  top: 6.67%;
  left: 52.50%;
}

.element-home-iphone .vector-10 {
  position: absolute;
  width: 91.25%;
  height: 74.58%;
  top: 25.42%;
  left: 8.75%;
}

.element-home-iphone .festival-at-a-glance {
  display: flex;
  align-items: flex-start;
  padding: 10px 8px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  background-color: #f5f7fa;
  border-radius: 11px;
  overflow: hidden;
  border: 1px solid;
  border-color: #e2e7ee;
}

.element-home-iphone .div-4 {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
  position: relative;
  flex: 1;
  flex-grow: 1;
}

.element-home-iphone .text-wrapper-7 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Barlow Condensed-Black", Helvetica;
  font-weight: 900;
  color: #a63b0b;
  font-size: 22px;
  letter-spacing: 0;
  line-height: 26px;
  white-space: nowrap;
}

.element-home-iphone .text-wrapper-8 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #536178;
  font-size: 8px;
  letter-spacing: 0.7px;
  line-height: 10px;
  white-space: nowrap;
}

.element-home-iphone .REGISTER-NOW {
  display: flex;
  height: 50px;
  align-items: center;
  justify-content: center;
  gap: 10px;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #ff6b24;
  border-radius: 12px;
  overflow: hidden;
}

.element-home-iphone .text-wrapper-9 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #101c35;
  font-size: 13px;
  letter-spacing: 0.85px;
  line-height: 16px;
  white-space: nowrap;
}

.element-home-iphone .vector-wrapper {
  position: relative;
  width: 18px;
  height: 18px;
}

.element-home-iphone .vector-11 {
  position: absolute;
  width: 88.19%;
  height: 79.86%;
  top: 20.14%;
  left: 11.81%;
}

.element-home-iphone .tab-bar {
  flex-direction: column;
  align-items: flex-start;
  gap: 1px;
  padding: 7px 20px 2px;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  border-top-width: 1px;
  border-top-style: solid;
  border-color: #e2e7ee;
  display: flex;
  position: relative;
}

.element-home-iphone .tabs {
  display: flex;
  align-items: center;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  overflow: hidden;
}

.element-home-iphone .div-5 {
  display: flex;
  flex-direction: column;
  height: 52px;
  align-items: center;
  justify-content: center;
  gap: 3px;
  position: relative;
  flex: 1;
  flex-grow: 1;
}

.element-home-iphone .tab-icon {
  display: flex;
  width: 53px;
  height: 27px;
  align-items: center;
  justify-content: center;
  position: relative;
  background-color: #fff1e8;
  border-radius: 13.5px;
  overflow: hidden;
}

.element-home-iphone .div-6 {
  position: relative;
  width: 19px;
  height: 19px;
}

.element-home-iphone .vector-12 {
  position: absolute;
  width: 92.11%;
  height: 92.11%;
  top: 7.89%;
  left: 7.89%;
}

.element-home-iphone .text-wrapper-10 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #101c35;
  font-size: 10px;
  letter-spacing: 0;
  line-height: 13px;
  white-space: nowrap;
}

.element-home-iphone .div-wrapper {
  width: 53px;
  height: 27px;
  align-items: center;
  justify-content: center;
  border-radius: 13.5px;
  overflow: hidden;
  display: flex;
  position: relative;
}

.element-home-iphone .vector-13 {
  position: absolute;
  width: 92.11%;
  height: 83.77%;
  top: 16.23%;
  left: 7.89%;
}

.element-home-iphone .text-wrapper-11 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #536178;
  font-size: 10px;
  letter-spacing: 0;
  line-height: 13px;
  white-space: nowrap;
}

.element-home-iphone .vector-14 {
  position: absolute;
  width: 83.77%;
  height: 92.11%;
  top: 7.89%;
  left: 16.23%;
}

.element-home-iphone .home-indicator-area {
  display: flex;
  height: 16px;
  align-items: center;
  justify-content: center;
  position: relative;
  align-self: stretch;
  width: 100%;
}

.element-home-iphone .home-indicator {
  position: relative;
  width: 122px;
  height: 4px;
  background-color: #101c35;
  border-radius: 2px;
}
```

## EVENT
```
# html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="element-events-iphone" ><div class="status-bar" ><div class="text-wrapper" >9:41</div>
<img class="system-indicators" src="img/system-indicators.svg" />
<div class="dynamic-island" ></div></div>
<div class="events-header" ><div class="events-eyebrow" ><div class="orange-dash" ></div>
<div class="THE-LINEUP" >THE LINEUP&nbsp;&nbsp;/&nbsp;&nbsp;2026</div></div>
<div class="EXPLORE-SPORTS" >EXPLORE SPORTS<br/>EVENTS</div>
<div class="search-events" ><div class="div" ><img class="vector" src="img/vector-12.svg" />
<img class="img" src="img/vector-30.svg" /></div>
<div class="text-wrapper-2" >Search sports events</div></div>
<div class="search-sport-options" ><div class="div-2" ><div class="filter-all-sports" ><div class="text-wrapper-3" >All sports</div></div>
<div class="div-wrapper" ><div class="text-wrapper-4" >Football</div></div>
<div class="div-wrapper" ><div class="text-wrapper-4" >Cricket</div></div></div>
<div class="div-2" ><div class="div-wrapper" ><div class="text-wrapper-4" >Basketball</div></div>
<div class="div-wrapper" ><div class="text-wrapper-4" >Volleyball</div></div>
<div class="div-wrapper" ><div class="text-wrapper-4" >Athletics</div></div></div></div></div>
<div class="events-viewport" ><div class="scrollable-event" ><div class="event-list-summary" ><div class="text-wrapper-5" >ALL EVENTS</div>
<div class="text-wrapper-6" >05 SPORTS</div></div>
<div class="div-3" ><div class="event-photo" ><div class="event-number" ><div class="text-wrapper-7" >01 / 05</div></div></div>
<div class="event-details" ><div class="text-wrapper-8" >Football</div>
<p class="p" >A fast-paced 11-a-side tournament for college squads.</p>
<div class="date-and-venue" ><div class="div-4" ><div class="div-5" ><img class="vector-2" src="img/vector-3.svg" />
<img class="vector-3" src="img/vector-14.svg" /></div>
<div class="text-wrapper-9" >16 OCT 2026</div></div>
<div class="div-4" ><div class="div-5" ><img class="vector-4" src="img/vector-7.svg" />
<img class="vector-5" src="img/vector-17.svg" /></div>
<div class="text-wrapper-10" >Main Stadium</div></div></div>
<div class="REGISTER-NOW" ><div class="text-wrapper-11" >REGISTER NOW</div>
<div class="arrow-icon" ><img class="vector-6" src="img/vector-4.svg" /></div></div></div></div>
<div class="div-3" ><div class="event-number-wrapper" ><div class="event-number" ><div class="text-wrapper-7" >02 / 05</div></div></div>
<div class="event-details" ><div class="text-wrapper-8" >Cricket</div>
<p class="p" >Bring your best XI to a limited-overs campus showdown.</p>
<div class="date-and-venue" ><div class="div-4" ><div class="div-5" ><img class="vector-2" src="img/vector-26.svg" />
<img class="vector-3" src="img/vector-28.svg" /></div>
<div class="text-wrapper-9" >16 OCT 2026</div></div>
<div class="div-4" ><div class="div-5" ><img class="vector-4" src="img/vector-13.svg" />
<img class="vector-5" src="img/image.svg" /></div>
<div class="text-wrapper-10" >Oval Cricket Ground</div></div></div>
<div class="REGISTER-NOW" ><div class="text-wrapper-11" >REGISTER NOW</div>
<div class="arrow-icon" ><img class="vector-6" src="img/vector-11.svg" /></div></div></div></div>
<div class="div-3" ><div class="event-photo-2" ><div class="event-number" ><div class="text-wrapper-7" >03 / 05</div></div></div>
<div class="event-details" ><div class="text-wrapper-8" >Basketball</div>
<p class="p" >Take the court for high-energy 5-on-5 competition.</p>
<div class="date-and-venue" ><div class="div-4" ><div class="div-5" ><img class="vector-2" src="img/vector-16.svg" />
<img class="vector-3" src="img/vector-8.svg" /></div>
<div class="text-wrapper-9" >17 OCT 2026</div></div>
<div class="div-4" ><div class="div-5" ><img class="vector-4" src="img/vector-22.svg" />
<img class="vector-5" src="img/vector-18.svg" /></div>
<div class="text-wrapper-10" >Indoor Arena</div></div></div>
<div class="REGISTER-NOW" ><div class="text-wrapper-11" >REGISTER NOW</div>
<div class="arrow-icon" ><img class="vector-6" src="img/vector-19.svg" /></div></div></div></div>
<div class="div-3" ><div class="event-photo-3" ><div class="event-number" ><div class="text-wrapper-7" >04 / 05</div></div></div>
<div class="event-details" ><div class="text-wrapper-8" >Volleyball</div>
<p class="p" >Rally with your college team in a 6-a-side tournament.</p>
<div class="date-and-venue" ><div class="div-4" ><div class="div-5" ><img class="vector-2" src="img/vector-29.svg" />
<img class="vector-3" src="img/vector-20.svg" /></div>
<div class="text-wrapper-9" >17 OCT 2026</div></div>
<div class="div-4" ><div class="div-5" ><img class="vector-4" src="img/vector-2.svg" />
<img class="vector-5" src="img/vector-21.svg" /></div>
<div class="text-wrapper-10" >Court 2, Sports Complex</div></div></div>
<div class="REGISTER-NOW" ><div class="text-wrapper-11" >REGISTER NOW</div>
<div class="arrow-icon" ><img class="vector-6" src="img/vector-9.svg" /></div></div></div></div>
<div class="div-3" ><div class="event-photo-4" ><div class="event-number" ><div class="text-wrapper-7" >05 / 05</div></div></div>
<div class="event-details" ><div class="text-wrapper-8" >Athletics</div>
<p class="p" >Compete in sprints, relays, and field events.</p>
<div class="date-and-venue" ><div class="div-4" ><div class="div-5" ><img class="vector-2" src="img/vector-10.svg" />
<img class="vector-3" src="img/vector-6.svg" /></div>
<div class="text-wrapper-9" >18 OCT 2026</div></div>
<div class="div-4" ><div class="div-5" ><img class="vector-4" src="img/vector-27.svg" />
<img class="vector-5" src="img/vector-25.svg" /></div>
<div class="text-wrapper-10" >Track &amp; Field Arena</div></div></div>
<div class="REGISTER-NOW" ><div class="text-wrapper-11" >REGISTER NOW</div>
<div class="arrow-icon" ><img class="vector-6" src="img/vector-24.svg" /></div></div></div></div></div></div>
<div class="tab-bar" ><div class="tabs" ><div class="div-6" ><div class="tab-icon" ><div class="div" ><img class="vector-7" src="img/vector.svg" /></div></div>
<div class="text-wrapper-12" >Home</div></div>
<div class="div-6" ><div class="events-icon-wrapper" ><div class="div" ><img class="vector-8" src="img/vector-15.svg" />
<img class="vector-7" src="img/vector-5.svg" /></div></div>
<div class="text-wrapper-13" >Events</div></div>
<div class="div-6" ><div class="tab-icon" ><div class="div" ><img class="vector-9" src="img/vector-23.svg" /></div></div>
<div class="text-wrapper-12" >Register</div></div></div>
<div class="home-indicator-area" ><div class="home-indicator" ></div></div></div></div>
</body>
</html>
```
```
#css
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Barlow Condensed-Black", "weight": "900", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Barlow Condensed-Black";
  src: local("Barlow Condensed-Black");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Medium";
  src: local("Inter-Medium");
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
.element-events-iphone {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  align-items: flex-start;
  position: relative;
  background-color: #ffffff;
}

.element-events-iphone .status-bar {
  display: flex;
  height: 46px;
  align-items: center;
  justify-content: space-between;
  padding: 0px 20px;
  position: relative;
  align-self: stretch;
  width: 100%;
}

.element-events-iphone .text-wrapper {
  position: relative;
  width: fit-content;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #101c35;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.element-events-iphone .system-indicators {
  position: relative;
  flex: 0 0 auto;
}

.element-events-iphone .dynamic-island {
  position: absolute;
  top: 10px;
  left: 144px;
  width: 104px;
  height: 25px;
  background-color: #080b10;
  border-radius: 14px;
}

.element-events-iphone .events-header {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 10px;
  padding: 12px 20px 16px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  background-color: #101c35;
  overflow: hidden;
}

.element-events-iphone .events-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  position: relative;
  flex: 0 0 auto;
}

.element-events-iphone .orange-dash {
  position: relative;
  width: 15px;
  height: 3px;
  background-color: #ff6b24;
  border-radius: 1.5px;
}

.element-events-iphone .THE-LINEUP {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ff9868;
  font-size: 10px;
  letter-spacing: 1.65px;
  line-height: 13px;
  white-space: nowrap;
}

.element-events-iphone .EXPLORE-SPORTS {
  position: relative;
  align-self: stretch;
  font-family: "Barlow Condensed-Black", Helvetica;
  font-weight: 900;
  color: #ffffff;
  font-size: 47px;
  letter-spacing: 0.15px;
  line-height: 40px;
}

.element-events-iphone .search-events {
  display: flex;
  height: 44px;
  align-items: center;
  gap: 10px;
  padding: 0px 13px;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #ffffff;
  border-radius: 10px;
  overflow: hidden;
}

.element-events-iphone .div {
  position: relative;
  width: 19px;
  height: 19px;
}

.element-events-iphone .vector {
  position: absolute;
  width: 87.94%;
  height: 87.94%;
  top: 12.06%;
  left: 12.06%;
}

.element-events-iphone .img {
  position: absolute;
  width: 37.94%;
  height: 37.94%;
  top: 62.06%;
  left: 62.06%;
}

.element-events-iphone .text-wrapper-2 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #536178;
  font-size: 13px;
  letter-spacing: 0;
  line-height: 16px;
  white-space: nowrap;
}

.element-events-iphone .search-sport-options {
  display: flex;
  flex-direction: column;
  width: 353px;
  align-items: flex-start;
  gap: 5px;
  padding: 8px 9px;
  position: relative;
  align-self: stretch;
  flex: 0 0 auto;
  margin-bottom: -16px;
  background-color: #1d2b46;
  border-radius: 10px;
  overflow: hidden;
}

.element-events-iphone .div-2 {
  display: inline-flex;
  align-items: flex-start;
  gap: 6px;
  position: relative;
  flex: 0 0 auto;
  margin-top: -8px;
  margin-left: -9px;
}

.element-events-iphone .filter-all-sports {
  display: inline-flex;
  align-items: flex-start;
  padding: 8px 10px;
  position: relative;
  flex: 0 0 auto;
  background-color: #ff6b24;
  border-radius: 6px;
  overflow: hidden;
}

.element-events-iphone .text-wrapper-3 {
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  letter-spacing: 0;
  line-height: 13px;
  position: relative;
  width: fit-content;
  margin-top: -1px;
  color: #101c35;
  font-size: 11px;
  white-space: nowrap;
}

.element-events-iphone .div-wrapper {
  display: inline-flex;
  align-items: flex-start;
  padding: 8px 10px;
  position: relative;
  flex: 0 0 auto;
  background-color: #34435f;
  border-radius: 6px;
  overflow: hidden;
}

.element-events-iphone .text-wrapper-4 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #ffffff;
  font-size: 11px;
  letter-spacing: 0;
  line-height: 13px;
  white-space: nowrap;
}

.element-events-iphone .events-viewport {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  position: relative;
  flex: 1;
  align-self: stretch;
  width: 100%;
  flex-grow: 1;
  background-color: #f5f7fa;
  overflow: hidden;
  overflow-y: scroll;
}

.element-events-iphone .events-viewport::-webkit-scrollbar {
  width: 0;
  display: none;
}

.element-events-iphone .scrollable-event {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 13px;
  padding: 16px 20px 18px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.element-events-iphone .event-list-summary {
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.element-events-iphone .text-wrapper-5 {
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  letter-spacing: 1.45px;
  line-height: 14px;
  position: relative;
  width: fit-content;
  margin-top: -1px;
  color: #101c35;
  font-size: 11px;
  white-space: nowrap;
}

.element-events-iphone .text-wrapper-6 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #536178;
  font-size: 10px;
  letter-spacing: 1.2px;
  line-height: 14px;
  white-space: nowrap;
}

.element-events-iphone .div-3 {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  background-color: #ffffff;
  border-radius: 15px;
  overflow: hidden;
  border: 1px solid;
  border-color: #e2e7ee;
}

.element-events-iphone .event-photo {
  position: relative;
  align-self: stretch;
  width: 100%;
  height: 115px;
  background-image: url(./img/event-photo.png);
  background-size: cover;
  background-position: 50% 50%;
}

.element-events-iphone .event-number {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 5px 8px;
  position: relative;
  top: 10px;
  left: 11px;
  background-color: #101c35;
  border-radius: 5px;
  overflow: hidden;
}

.element-events-iphone .text-wrapper-7 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 9px;
  letter-spacing: 1px;
  line-height: 12px;
  white-space: nowrap;
}

.element-events-iphone .event-details {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 7px;
  padding: 12px 13px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.element-events-iphone .text-wrapper-8 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Barlow Condensed-Black", Helvetica;
  font-weight: 900;
  color: #101c35;
  font-size: 29px;
  letter-spacing: 0.1px;
  line-height: 28px;
  white-space: nowrap;
}

.element-events-iphone .p {
  position: relative;
  align-self: stretch;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #536178;
  font-size: 12px;
  letter-spacing: 0;
  line-height: 16px;
}

.element-events-iphone .date-and-venue {
  display: flex;
  align-items: center;
  gap: 8px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.element-events-iphone .div-4 {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  position: relative;
  flex: 0 0 auto;
}

.element-events-iphone .div-5 {
  position: relative;
  width: 13px;
  height: 13px;
}

.element-events-iphone .vector-2 {
  position: absolute;
  width: 87.50%;
  height: 79.17%;
  top: 20.83%;
  left: 12.50%;
}

.element-events-iphone .vector-3 {
  position: absolute;
  width: 87.50%;
  height: 87.50%;
  top: 12.50%;
  left: 12.50%;
}

.element-events-iphone .text-wrapper-9 {
  position: relative;
  width: fit-content;
  margin-top: -0.5px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #101c35;
  font-size: 9px;
  letter-spacing: 0.3px;
  line-height: 12px;
  white-space: nowrap;
}

.element-events-iphone .vector-4 {
  position: absolute;
  width: 83.33%;
  height: 91.67%;
  top: 8.33%;
  left: 16.67%;
}

.element-events-iphone .vector-5 {
  position: absolute;
  width: 60.42%;
  height: 68.75%;
  top: 31.25%;
  left: 39.58%;
}

.element-events-iphone .text-wrapper-10 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #101c35;
  font-size: 10px;
  letter-spacing: 0;
  line-height: 13px;
  white-space: nowrap;
}

.element-events-iphone .REGISTER-NOW {
  display: flex;
  height: 34px;
  align-items: center;
  justify-content: center;
  gap: 10px;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #fff1e8;
  border-radius: 12px;
  overflow: hidden;
}

.element-events-iphone .text-wrapper-11 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #101c35;
  font-size: 13px;
  letter-spacing: 0.85px;
  line-height: 16px;
  white-space: nowrap;
}

.element-events-iphone .arrow-icon {
  position: relative;
  width: 18px;
  height: 18px;
}

.element-events-iphone .vector-6 {
  position: absolute;
  width: 83.33%;
  height: 75.00%;
  top: 25.00%;
  left: 16.67%;
}

.element-events-iphone .event-number-wrapper {
  position: relative;
  align-self: stretch;
  width: 100%;
  height: 115px;
  background-image: url(./img/image.png);
  background-size: cover;
  background-position: 50% 50%;
}

.element-events-iphone .event-photo-2 {
  position: relative;
  align-self: stretch;
  width: 100%;
  height: 115px;
  background-image: url(./img/event-photo-3.png);
  background-size: cover;
  background-position: 50% 50%;
}

.element-events-iphone .event-photo-3 {
  position: relative;
  align-self: stretch;
  width: 100%;
  height: 115px;
  background-image: url(./img/event-photo-2.png);
  background-size: cover;
  background-position: 50% 50%;
}

.element-events-iphone .event-photo-4 {
  position: relative;
  align-self: stretch;
  width: 100%;
  height: 115px;
  background-image: url(./img/event-photo-4.png);
  background-size: cover;
  background-position: 50% 50%;
}

.element-events-iphone .tab-bar {
  flex-direction: column;
  align-items: flex-start;
  gap: 1px;
  padding: 7px 20px 2px;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  border-top-width: 1px;
  border-top-style: solid;
  border-color: #e2e7ee;
  display: flex;
  position: relative;
}

.element-events-iphone .tabs {
  display: flex;
  align-items: center;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  overflow: hidden;
}

.element-events-iphone .div-6 {
  flex-direction: column;
  height: 52px;
  align-items: center;
  justify-content: center;
  gap: 3px;
  flex: 1;
  flex-grow: 1;
  display: flex;
  position: relative;
}

.element-events-iphone .tab-icon {
  width: 53px;
  height: 27px;
  align-items: center;
  justify-content: center;
  border-radius: 13.5px;
  overflow: hidden;
  display: flex;
  position: relative;
}

.element-events-iphone .vector-7 {
  position: absolute;
  width: 92.11%;
  height: 92.11%;
  top: 7.89%;
  left: 7.89%;
}

.element-events-iphone .text-wrapper-12 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #536178;
  font-size: 10px;
  letter-spacing: 0;
  line-height: 13px;
  white-space: nowrap;
}

.element-events-iphone .events-icon-wrapper {
  display: flex;
  width: 53px;
  height: 27px;
  align-items: center;
  justify-content: center;
  position: relative;
  background-color: #fff1e8;
  border-radius: 13.5px;
  overflow: hidden;
}

.element-events-iphone .vector-8 {
  position: absolute;
  width: 92.11%;
  height: 83.77%;
  top: 16.23%;
  left: 7.89%;
}

.element-events-iphone .text-wrapper-13 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #101c35;
  font-size: 10px;
  letter-spacing: 0;
  line-height: 13px;
  white-space: nowrap;
}

.element-events-iphone .vector-9 {
  position: absolute;
  width: 83.77%;
  height: 92.11%;
  top: 7.89%;
  left: 16.23%;
}

.element-events-iphone .home-indicator-area {
  display: flex;
  height: 16px;
  align-items: center;
  justify-content: center;
  position: relative;
  align-self: stretch;
  width: 100%;
}

.element-events-iphone .home-indicator {
  position: relative;
  width: 122px;
  height: 4px;
  background-color: #101c35;
  border-radius: 2px;
}
```

## REGISTRATION
```
# html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="element-registration" ><div class="status-bar" ><div class="text-wrapper" >9:41</div>
<img class="system-indicators" src="img/system-indicators.svg" />
<div class="dynamic-island" ></div></div>
<div class="registration-header" ><div class="back" ><div class="vector-wrapper" ><img class="vector" src="img/vector-19.svg" /></div>
<div class="div" >Back</div></div>
<div class="text-wrapper-2" >EVENT REGISTRATION</div>
<p class="p" >Represent your college at Sports Fest 2026.</p></div>
<div class="registration" ><div class="scrollable" ><div class="section-marker" ><div class="orange-dash" ></div>
<div class="text-wrapper-3" >01 / PARTICIPANT DETAILS</div>
<div class="use-sample-details" ><div class="text-wrapper-4" >USE SAMPLE</div></div></div>
<div class="div-2" ><div class="text-wrapper-5" >Full Name</div>
<div class="div-3" ><div class="text-wrapper-6" >Enter your full name</div></div></div>
<div class="contact-details" ><div class="div-4" ><div class="text-wrapper-5" >Email Address</div>
<div class="div-3" ><div class="text-wrapper-6" >you@college.edu</div></div></div>
<div class="div-4" ><div class="text-wrapper-5" >Phone Number</div>
<div class="div-3" ><div class="text-wrapper-6" >Enter phone number</div></div></div></div>
<div class="div-2" ><div class="text-wrapper-5" >College Name</div>
<div class="div-3" ><div class="text-wrapper-6" >Enter your college</div></div></div>
<div class="academic-details" ><div class="div-4" ><div class="text-wrapper-5" >Department</div>
<div class="div-3" ><div class="text-wrapper-6" >Enter department</div></div></div>
<div class="year-of-study" ><div class="text-wrapper-5" >Year of Study</div>
<div class="div-3" ><div class="text-wrapper-6" >Select year</div>
<div class="div-5" ><img class="img" src="img/vector-12.svg" /></div></div>
<div class="year-options" ><div class="div-wrapper" ><div class="text-wrapper-7" >First year</div></div>
<div class="div-wrapper" ><div class="text-wrapper-7" >Second year</div></div>
<div class="div-wrapper" ><div class="text-wrapper-7" >Third year</div></div>
<div class="div-wrapper" ><div class="text-wrapper-7" >Fourth year</div></div>
<div class="div-wrapper" ><div class="text-wrapper-7" >Postgraduate</div></div></div></div></div>
<div class="section-marker" ><div class="orange-dash" ></div>
<div class="text-wrapper-8" >02 / EVENT DETAILS</div></div>
<div class="div-6" ><div class="text-wrapper-5" >Select Sport</div>
<div class="div-3" ><div class="text-wrapper-6" >Choose a sport</div>
<div class="div-5" ><img class="img" src="img/vector-4.svg" /></div></div>
<div class="div-7" ><div class="div-8" ><div class="div-5" ><img class="vector-2" src="img/image.svg" />
<img class="vector-3" src="img/vector-6.svg" /></div>
<div class="text-wrapper-9" >Football</div></div>
<div class="div-8" ><div class="div-5" ><img class="vector-4" src="img/vector.svg" />
<img class="vector-5" src="img/vector-5.svg" /></div>
<div class="text-wrapper-9" >Cricket</div></div>
<div class="div-8" ><div class="div-5" ><img class="vector-2" src="img/vector-3.svg" />
<img class="vector-2" src="img/vector-10.svg" /></div>
<div class="text-wrapper-9" >Basketball</div></div>
<div class="div-8" ><div class="div-5" ><img class="vector-2" src="img/vector-13.svg" />
<img class="vector-6" src="img/vector-18.svg" /></div>
<div class="text-wrapper-9" >Volleyball</div></div>
<div class="div-8" ><div class="div-5" ><img class="vector-7" src="img/vector-16.svg" />
<img class="vector-8" src="img/vector-9.svg" /></div>
<div class="text-wrapper-9" >Athletics</div></div></div></div>
<div class="div-6" ><div class="text-wrapper-5" >Gender</div>
<div class="div-3" ><div class="text-wrapper-6" >Select gender</div>
<div class="div-5" ><img class="img" src="img/vector-8.svg" /></div></div>
<div class="div-7" ><div class="div-wrapper-2" ><div class="text-wrapper-5" >Woman</div></div>
<div class="div-wrapper-2" ><div class="text-wrapper-5" >Man</div></div>
<div class="div-wrapper-2" ><div class="text-wrapper-5" >Non-binary</div></div>
<div class="div-wrapper-2" ><div class="text-wrapper-5" >Prefer not to say</div></div></div></div>
<div class="div-2" ><div class="text-wrapper-5" >Team Name (Optional)</div>
<div class="div-3" ><div class="text-wrapper-6" >Enter your team name</div></div></div>
<div class="accept-rules-and" ><div class="checkbox" ><div class="check-icon" ><img class="vector-9" src="img/vector-7.svg" /></div></div>
<p class="text-wrapper-10" >I accept the rules and regulations.</p></div></div></div>
<div class="registration-dock" ><div class="SUBMIT-REGISTRATION" ><div class="text-wrapper-11" >SUBMIT REGISTRATION</div>
<div class="vector-wrapper" ><img class="vector-10" src="img/vector-14.svg" /></div></div>
<div class="registration-note" ><div class="lock-icon" ><img class="vector-11" src="img/vector-17.svg" />
<img class="vector-12" src="img/vector-15.svg" /></div>
<p class="text-wrapper-12" >Your details stay with the festival team.</p></div>
<div class="home-indicator-area" ><div class="home-indicator" ></div></div></div>
<div class="success-dialog-wrapper" ><div class="success-dialog" ><div class="confirmation-mark" ><div class="img-wrapper" ><img class="vector-9" src="img/vector-11.svg" /></div></div>
<div class="text-wrapper-13" >REGISTRATION SUCCESSFUL</div>
<p class="text-wrapper-14" >Your registration for Sports Fest 2026 has been submitted.</p>
<div class="BACK-TO-HOME" ><div class="text-wrapper-11" >BACK TO HOME</div>
<div class="vector-wrapper" ><img class="vector-13" src="img/vector-2.svg" /></div></div></div></div></div>
</body>
</html>
```
```
# css
/* Add font files for Barlow Condensed */
@font-face {
  font-family: 'Barlow Condensed';
  src: url('fonts/barlow-condensed.woff2') format('woff2'),
       url('fonts/barlow-condensed.woff') format('woff');
  font-weight: normal;
  font-style: normal;
}

:root {
  --font-family-inter: 'Inter', sans-serif;
  --font-family-barlow-condensed: 'Barlow Condensed', sans-serif;
  --text-rgb-16-28-53: rgba(16, 28, 53, 1);
  --text-white: rgba(255, 255, 255, 1);
  --text-rgb-215-223-235: rgba(215, 223, 235, 1);
  --text-rgb-83-97-120: rgba(83, 97, 120, 1);
  --text-rgb-166-59-11: rgba(166, 59, 11, 1);
}

.text-rgb-16-28-53 {
  color: var(--text-rgb-16-28-53);
}

.text-white {
  color: var(--text-white);
}

.text-rgb-215-223-235 {
  color: var(--text-rgb-215-223-235);
}

.text-rgb-83-97-120 {
  color: var(--text-rgb-83-97-120);
}

.text-rgb-166-59-11 {
  color: var(--text-rgb-166-59-11);
}

/* CSS Reset */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  width: 100%;
  min-height: 100vh;
  overflow-x: hidden;
}

img {
  max-width: 100%;
  height: auto;
}

/* Prototype Links */
a.prototype-link {
  text-decoration: none;
  color: inherit;
  display: contents;
}

.text-3 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 700;
  font-size: 14px;
  line-height: 18px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-16-28-53);
}

.vector-6 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  border: 3px solid rgba(16, 28, 53, 1);
  border: none;
  outline: none;
}

.signal-icon-5 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.vector-8 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  border: 1.75px solid rgba(16, 28, 53, 1);
  border: none;
  outline: none;
}

.wifi-icon-7 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.vector-10 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  border: 1.75px solid rgba(16, 28, 53, 1);
  border: none;
  outline: none;
}

.vector-11 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  fill: rgba(0, 0, 0, 1);
  border: none;
  outline: none;
}

.vector-12 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  border: 1.75px solid rgba(16, 28, 53, 1);
  border: none;
  outline: none;
}

.battery-icon-9 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.system-indicators-4 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  gap: 4px;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.dynamic-island-13 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  background-color: rgba(8, 11, 16, 1);
  border-radius: 14px;
}

.status-bar-2 {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
  padding: 0px 20px 0px 20px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 100%;
}

.vector-17 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  border: 1.75px solid rgba(255, 255, 255, 1);
  border: none;
  outline: none;
}

.back-icon-16 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.text-18 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 700;
  font-size: 12px;
  line-height: 16px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-white);
}

.back-15 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  gap: 7px;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 20.865139949109416%;
  border-radius: 7px;
}

.text-19 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-barlow-condensed);
  font-weight: normal;
  font-size: 41px;
  letter-spacing: 0.15000000596046448px;
  line-height: 43px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-white);
}

.text-20 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: normal;
  font-size: 12px;
  line-height: 17px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-215-223-235);
}

.registration-header-14 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  gap: 6px;
  padding: 8px 20px 12px 20px;
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  background-color: rgba(16, 28, 53, 1);
}

.orange-dash-24 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 4.2492917847025495%;
  background-color: rgba(255, 107, 36, 1);
  border-radius: 1.5px;
}

.text-25 {
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 700;
  font-size: 10px;
  letter-spacing: 1.649999976158142px;
  line-height: 13px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-83-97-120);
}

.text-27 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 700;
  font-size: 9px;
  letter-spacing: 0.5px;
  line-height: 11px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-166-59-11);
}

.use-sample-details-26 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: flex-start;
  padding: 5px 7px 5px 7px;
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  background-color: rgba(255, 241, 232, 1);
  border-radius: 5px;
}

.section-marker-23 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  gap: 8px;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 89.82188295165395%;
}

.text-29 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 700;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-16-28-53);
}

.text-31 {
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: normal;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-83-97-120);
}

.input-full-name-30 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  gap: 4px;
  padding: 0px 11px 0px 11px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 100%;
  background-color: rgba(245, 247, 250, 1);
  border: 1px solid rgba(226, 231, 238, 1);
  border-radius: 9px;
}

.full-name-28 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  gap: 5px;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.text-34 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 700;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-16-28-53);
}

.text-36 {
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: normal;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-83-97-120);
}

.input-email-address-35 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  gap: 4px;
  padding: 0px 11px 0px 11px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 100%;
  background-color: rgba(245, 247, 250, 1);
  border: 1px solid rgba(226, 231, 238, 1);
  border-radius: 9px;
}

.email-address-33 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  gap: 5px;
  padding: 0px;
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: auto;
}

.text-38 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 700;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-16-28-53);
}

.text-40 {
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: normal;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-83-97-120);
}

.input-phone-number-39 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  gap: 4px;
  padding: 0px 11px 0px 11px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 100%;
  background-color: rgba(245, 247, 250, 1);
  border: 1px solid rgba(226, 231, 238, 1);
  border-radius: 9px;
}

.phone-number-37 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  gap: 5px;
  padding: 0px;
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: auto;
}

.contact-details-32 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  gap: 10px;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 89.82188295165395%;
}

.text-42 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 700;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-16-28-53);
}

.text-44 {
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: normal;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-83-97-120);
}

.input-college-name-43 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  gap: 4px;
  padding: 0px 11px 0px 11px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 100%;
  background-color: rgba(245, 247, 250, 1);
  border: 1px solid rgba(226, 231, 238, 1);
  border-radius: 9px;
}

.college-name-41 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  gap: 5px;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.text-47 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 700;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-16-28-53);
}

.text-49 {
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: normal;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-83-97-120);
}

.input-department-48 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  gap: 4px;
  padding: 0px 11px 0px 11px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 100%;
  background-color: rgba(245, 247, 250, 1);
  border: 1px solid rgba(226, 231, 238, 1);
  border-radius: 9px;
}

.department-46 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  gap: 5px;
  padding: 0px;
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: auto;
}

.text-51 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 700;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-16-28-53);
}

.text-53 {
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: normal;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-83-97-120);
}

.vector-55 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  border: 1.75px solid rgba(83, 97, 120, 1);
  border: none;
  outline: none;
}

.chev-icon-54 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.input-year-of-study-52 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  gap: 4px;
  padding: 0px 11px 0px 11px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 100%;
  background-color: rgba(245, 247, 250, 1);
  border: 1px solid rgba(226, 231, 238, 1);
  border-radius: 9px;
}

.year-of-study-50 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  gap: 5px;
  padding: 0px;
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: auto;
}

.academic-details-45 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: flex-start;
  gap: 10px;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 89.82188295165395%;
}

.orange-dash-57 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 4.2492917847025495%;
  background-color: rgba(255, 107, 36, 1);
  border-radius: 1.5px;
}

.text-58 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 700;
  font-size: 10px;
  letter-spacing: 1.649999976158142px;
  line-height: 13px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-83-97-120);
}

.section-marker-56 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  gap: 8px;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 89.82188295165395%;
}

.text-60 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 700;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-16-28-53);
}

.text-62 {
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: normal;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-83-97-120);
}

.vector-64 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  border: 1.75px solid rgba(83, 97, 120, 1);
  border: none;
  outline: none;
}

.chev-icon-63 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.input-select-sport-61 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  gap: 4px;
  padding: 0px 11px 0px 11px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 100%;
  background-color: rgba(245, 247, 250, 1);
  border: 1px solid rgba(226, 231, 238, 1);
  border-radius: 9px;
}

.select-sport-59 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  gap: 5px;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.text-66 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 700;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-16-28-53);
}

.text-68 {
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: normal;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-83-97-120);
}

.vector-70 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  border: 1.75px solid rgba(83, 97, 120, 1);
  border: none;
  outline: none;
}

.chev-icon-69 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.input-gender-67 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  gap: 4px;
  padding: 0px 11px 0px 11px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 100%;
  background-color: rgba(245, 247, 250, 1);
  border: 1px solid rgba(226, 231, 238, 1);
  border-radius: 9px;
}

.gender-65 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  gap: 5px;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.text-72 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 700;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-16-28-53);
}

.text-74 {
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: normal;
  font-size: 12px;
  line-height: 15px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-83-97-120);
}

.node-73 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  gap: 4px;
  padding: 0px 11px 0px 11px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 100%;
  background-color: rgba(245, 247, 250, 1);
  border: 1px solid rgba(226, 231, 238, 1);
  border-radius: 9px;
}

.team-name-optional-71 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  gap: 5px;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.checkbox-76 {
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 5.382436260623229%;
  background-color: rgba(255, 255, 255, 1);
  border: 1px solid rgba(83, 97, 120, 1);
  border-radius: 4px;
}

.text-77 {
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 500;
  font-size: 12px;
  line-height: 16px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-16-28-53);
}

.node-75 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  gap: 8px;
  padding: 4px 0px 4px 0px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 89.82188295165395%;
}

.node-22 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  gap: 8px;
  padding: 13px 20px 10px 20px;
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.node-21 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  padding: 0px;
  flex-grow: 1;
  flex-shrink: 1;
  width: 100%;
}

.text-80 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 700;
  font-size: 13px;
  letter-spacing: 0.8500000238418579px;
  line-height: 16px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-16-28-53);
}

.vector-82 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  border: 1.75px solid rgba(16, 28, 53, 1);
  border: none;
  outline: none;
}

.arrow-icon-81 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.submit-registration-79 {
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
  gap: 10px;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 89.82188295165395%;
  background-color: rgba(255, 107, 36, 1);
  border-radius: 12px;
}

.vector-85 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  border: 1.75px solid rgba(83, 97, 120, 1);
  border: none;
  outline: none;
}

.vector-86 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  border: 1.75px solid rgba(83, 97, 120, 1);
  border: none;
  outline: none;
}

.lock-icon-84 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
}

.text-87 {
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  text-align: left;
  font-family: var(--font-family-inter);
  font-weight: 500;
  font-size: 10px;
  line-height: 13px;
  text-decoration: none;
  text-transform: none;
  color: var(--text-rgb-83-97-120);
}

.registration-note-83 {
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
  gap: 5px;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 89.82188295165395%;
}

.home-indicator-89 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 34.56090651558073%;
  background-color: rgba(16, 28, 53, 1);
  border-radius: 2px;
}

.home-indicator-area-88 {
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
  padding: 0px;
  flex-grow: 0;
  flex-shrink: 1;
  width: 89.82188295165395%;
}

.registration-dock-78 {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  gap: 6px;
  padding: 10px 20px 2px 20px;
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  border-top: 1px solid rgba(226, 231, 238, 1);
}

.node-1 {
@media (max-width: 1440px) {
  .node-1 {
    padding-left: 24px;
    padding-right: 24px;
  }
}

@media (max-width: 768px) {
  .node-1 {
    padding-left: 16px;
    padding-right: 16px;
  }
}
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: flex-start;
  padding: 0px;
  width: 100%;
  min-height: 100vh;
  margin: 0 auto;
  max-width: 393px;
  flex-grow: 0;
  flex-shrink: 1;
  background-color: rgba(255, 255, 255, 1);
```

## OUTPUT:
![alt text](<screenshot/Screenshot 2026-12-12 183405.png>)
![alt text](<screenshot/Screenshot 2026-12-12 183439.png>)
![alt text](<screenshot/Screenshot 2026-12-12 183513.png>)
## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.

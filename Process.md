# Week 1

## Choosing a theme and a matching concept

On the first day of the CSSttR project I chose one of the four themes: control center. I chose this theme because I already had some cool ideas with it and it's a theme that comes with lots of freedom and customization. These are the ideas I came up with that day:

- 80s recorder / cassette player that plays music from this decade 
- 80s arcade machine like a slot machine, pinball machine or candy grabber machine
- A diskjockey that creates music
- Making a typographic poster with the HTML input element
- Building an isometric city

## Brainstorming about ways to trigger events

Before I picked a concept I wanted to get a clear understanding of what kind of elements are available for the user to trigger an event:

- Hover > user can change element when hovering over an element
- Button > user can set an active state
- Input radio / input check > user can choose between having one or more active states 
- Input range > user can change element gradually 
- Input tekst > user can change text in input fields

What can be changed?

- Color
- Position
- Scale
- Pattern
- Motion 
- Text
- Image
- Music

## Test 1: Typographic poster

The first idea I started to prototype in HTML and CSS was the typographic poster idea. I saw this poster on Pinterest: 

![848adb8180512234af1d7ac594ca8a10](https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/f146fb8f-3741-4807-a81c-f35072d8dfff)

I wanted to create a dynamic poster where users can fill in their own name or chosen word and make a screenshot of it so you have a cool graphic. In order to create this cool typographic effect I tried to make the input text in 3D but unfortunately I couldn't find a way to achieve this. See the tests I did below:

<img width="1488" alt="Scherm­afbeelding 2024-03-02 om 22 21 50" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/ef827fc3-4e48-4de0-b1bc-9f977f423d24">

<img width="1043" alt="Scherm­afbeelding 2024-03-02 om 22 56 36" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/f2bcc37a-80f0-4ccb-85fa-1723162f0b1d">

<img width="1076" alt="Scherm­afbeelding 2024-03-02 om 23 04 49" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/ca2dd3a4-58ac-4e13-8fe5-5c2c4d0d0887">

## Test 2: Isometric city builder

When I noticed that the typographic poster idea didn't work out as expected, I switched to building an isometric city builder. Here are some tests I did to make a start:

<img width="887" alt="Scherm­afbeelding 2024-03-03 om 16 59 39" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/12427088-cb6a-405b-863d-0a8bcb34659f">

<img width="1035" alt="Scherm­afbeelding 2024-03-03 om 17 48 07" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/5af44475-56c6-47e4-b8e4-b57ad47d7b4c">

Unfortunately it's not isometric yet and that's something I have to figure out next week. I do want to work out this idea tho because I think it can work out very nice if done well. I want to maybe add features like change of seasons, day / night, colors, weird events happening in the city etc... Lots of ideas. :)

# Week 2

## Figuring out working with isometric and 3D

Started week 2 by figuring out how I could make elements isometric and 3D. Found out by several example Codepens that I only needed to rotate the scene on the Y-axis bij 45 degrees en the X-axis by -30deg degrees. I also needed to turn off perspective but keep the preserve-3d CSS property to keep the effect:

<img width="1025" alt="Scherm­afbeelding 2024-03-04 om 12 55 27" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/37408b2b-ded4-4d94-a88e-df6455345dba">

## New idea

I came up with a new idea to make my control panel more interactive. When I was working with making those 'tiles' isometric I thought of the board game 'Rush Hour':

![my-first-rush-hour-thinkfun](https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/812a0558-6188-4ed9-984b-0bfa5b8be897)

I thought it would be fun to implement this into my isometric city. So I made a quick sketch in Figma and started building it:

<img width="472" alt="Scherm­afbeelding 2024-03-05 om 15 25 01" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/cc65972d-f8f7-4e8b-998f-d9652b8053ac">

<img width="1019" alt="Scherm­afbeelding 2024-03-05 om 15 24 30" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/3500cc24-7953-4bd6-94f6-8860c430100e">

The idea is that the user has to make a road to find a way out by rotating the tiles.

# Week 3

## Rotating tiles trick

By using the CSS input / label + :has trick I managed to make the tiles turn four times (each 90 degrees). I added a form to every tile with four inputs and labels, the inputs are 'invisible' but do work. When clicking on an input, the input underneath will 'appear' and the label will be triggered which is causing the tiles to turn.

<img width="788" alt="Scherm­afbeelding 2024-03-21 om 15 40 08" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/df3d3162-773b-49d6-80ac-5cc079cf1f07">

## Road

For the road and future items on the tiles I added 25 divs on the top surface of every tile and put them in a grid. I selected the divs with :is to color the roads.

<img width="819" alt="Scherm­afbeelding 2024-03-21 om 15 44 28" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/fdcaf302-a158-4831-84b9-ca3099b3e2e5">

# Week 4

## Buildings

To build the buildings, I first had to make the grid fixed because the divs would make the grid bigger. Then I added sections and placed them on the grid (col, 1, row, 1) and defined it with a var() so that every building is customizable. I also did that with the height, width and depth. To change this for every building I only had the define the root property in the belonging CSS selector. Positioning the planes of the buildings was kind of the same as making the tiles.

<img width="536" alt="Scherm­afbeelding 2024-03-21 om 15 45 18" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/45873340-8528-4835-a06a-39e5909ffbc8">

<img width="589" alt="Scherm­afbeelding 2024-03-21 om 15 45 34" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/27f71184-ee88-440d-83a0-6f7f4913ee68">

## Style

I had a bit of trouble choosing the style. My first idea was more of a 'realistic' style and also add a lot of buildings and details. I noticed it was very difficult to see the road so I tried to add opacity but the user experience would still be bad. So I started removing some buildings, only made 1x1 sizes of it and lowered them. I also wanted to have a theme that fits the game and to base colors, content, text etc.  on. 

<img width="1188" alt="Scherm­afbeelding 2024-03-16 om 14 41 14" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/f78954e1-eeea-40d5-9f1f-cf6ef6a7dd5f">
<img width="1184" alt="Scherm­afbeelding 2024-03-16 om 14 41 51" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/3329455a-918c-432b-8a05-62bcd181004b">
<img width="1005" alt="Scherm­afbeelding 2024-03-16 om 18 54 30" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/d56a9fbf-3b9b-491e-9cb6-38faa43517bb">
<img width="1016" alt="Scherm­afbeelding 2024-03-16 om 15 09 33" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/ec4a6100-8f7f-40f5-8074-6bd5f791c007">
<img width="1251" alt="Scherm­afbeelding 2024-03-18 om 13 01 19" src="https://github.com/lynnwolters/CSSttR-lynn-wolters/assets/47858242/31cff6cf-33c6-4b8c-b2f1-c8e85bd86fa3">


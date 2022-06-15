# Css Advanced <a name="cssbasics"></a>☘️ 
> - [Background & Images](#css.a.a)
> - [Filters](#css.a.b)
> - [Sizes & Units](#css.a.c)
> - [Using Margin:auto to center element](#css.a.d)
> - [Responsive Web Design](#css.a.e)
> - [Advanced Attribute Selectors](#advancedattributeselectors)
> - [Styling Forms](#css.a.f)
> - [Text & Fonts](#css.a.g)
# ===============================



## Background & Images<a name="css.a.a"></a>:
#### <b>background-image</b>
set one or more images as a backround on element
```css
#myDiv{
  background-image: url("freedom.jpg");
}
```
#### <b>background-color</b>
set background color for element
#### <b>background-position</b> 
_(for background image)_ 
set inital position relative to background position layer
```css
#myDiv{
       background-position: /*X:*/left 0%/*Y:*/bottom 20%; /* when not all image is displayed - the left side of the image will not be cuted out and 20% of the y axis cutted part will be from bottom*.
}
```
#### <b>background-size</b>
_(for background image)_ 
set size of background image
```css
#myDiv{
    background-size: 100%;/*not necessarily will fill the entire container*/
    background-size: cover;/*ensure that the image will always fill the entire container (will event zoom in the image to do so)*/
    background-size: contain; /* ensure that the whole image will be displayed (no matter if it fill the whole container)*/

}
```
#### <b>background-repeat</b>
_(for background image)_ 
define how background are repeated
#### <b>background-origin</b>
_(for background image)_ 
set background positioning area
#### <b>background-clip</b>
define whether background extends underneath border
#### <b>background-attachment</b>
_(for background image)_ 
set the scrolling behavior of the background image
#### <b> shorthand for all above : </b>
```css
#myDiv{
/*1.background-image
 2.background-position
 3. /
 4.background-size
 5.background-repeat
 6.background-origin + background-clip (common/seperated value)*/
background: url("freedom.jpg") left 10% bottom 20%/cover no-repeat border-box content-box;
}
```
#### [gradient](https://www.w3schools.com/css/css3_gradients.asp)
- gradient background is consider as an background image:
```html
 
    background-image:linear-gradient(to left top ,#650681 /*how much from background will be that color */20%,#5378bd,red); 
    /*linear-gradient(30deg ,#972bb8,#2d6bdf);*/
    background-image:radial-gradient(circle at  top  ,red,blue);/*radial-gradient(red,blue);*/
```
- here some gradient generators: [cssgradient](https://cssgradient.io/) , [colorzilla](http://www.colorzilla.com/gradient-editor/)
#### multi backgrounds
- you can set many multi background-images and 1 solid background color on the same element
```css
#myDiv{
    background:linear-gradient(to top ,rgba(80,68,18,0.7),transparent) , /*first background - will be on top of the image*/
    url("freedom.jpg") left 10% bottom 20%/cover no-repeat border-box content-box, /*second background*/
    purple; /*solid color background beneath*/ 
}
```
> ### Image
- ```<img>``` size defualt behavior - the image size set to the ```<img> ``` element will be the **default image size**. no matter if the image container is sized.
##### How to size the image:
- Option 1: sizing (height/width) the image element.
```css
                    .main-header__brand > img {
                        height:22px;
                    }

/*NOTE - height:100% will not work in this case because it will set the image size to his 100% size (not the container)*/
```
- Option 2: make image container to inline block element and set its size value + set the img size (height/width) to 100%
```css

                    .main-header__brand{
                        display:inline-block
                        height:22px;
                    }
                    .main-header__brand > img{
                        height:100%;
                    }
```

## [Filters](https://www.w3schools.com/howto/howto_css_image_effects.asp) <a name="css.a.b"> [⬆️](#cssbasics)</a>:
- you can add effects like : grayscale , blur etc. to element
- filter effects can be added to all elements (not only imgs)
```html
    filter: grayscale(70%);
    filter: grayscale(70%) blur(3px); /*cascading filters*/
```
## Sizes & Units<a name="css.a.c"></a> [⬆️](#cssbasics)</a>:
##### the common [units](https://www.w3schools.com/cssref/css_units.asp) we can use to apply size are : 
###### Relative Length
- em	- Relative to the font-size of the element (2em means 2 times the size of the current font)		
- rem	- Relative to font-size of the root element	
- vw	- Relative to 1% of the width of the viewport*	
- vh	- Relative to 1% of the height of the viewport*	
- vmin	- Relative to 1% of viewport's* smaller dimension	
- vmax	- Relative to 1% of viewport's* larger dimension	
- %	- Relative to the parent element
##### Absolute Length
- px    - pixels of the screen
 
**Absolute Length** - The absolute length units are fixed and a length expressed in any of these will appear as exactly that size.
Absolute length units are not recommended for use on screen, because screen sizes vary so much. However, they can be used if the output medium is known, such as for print layout.

**Relative Length** - Relative length units specify a length relative to another length property. Relative length units scales better between different rendering mediums.


#### 3 rules to remember when using sizing with percentage ( %)
1. element with ```position:fixed``` - **his containing block is the viewport** - which means when it get sized with % it will be relative to the viewport
```css
#myDiv{
position:fixed;
width:20% /*will be width of 20% of the viewport (window)*/
}
```
2. element with ```position:absolute``` - **his containing block is the closest ancestor that has position which is not static** and will be sized relative to that ancestor **content+padding** size
```html
<div class="ancestor-1">
  <div class="ancestor-2">
    <div class="myDiv">
    </div>
  </div>
</div>
```
```css
.ancestor-1{
 position:relative;
}

.myDiv{
 position:absolute;
 width:80%;/* 80% from the ancestor-1 div size (from the size of the content+padding) */
}

```
3. element with **position static/relative** - **his containing block is the closest ancestor that is a block level element** - will be sized relative to that ancestor **content only** size
##### height issue - when rule 3 (above) applied on element and the ancestor also has position static/relative. then when setting the element height - the element height will not be applied.
(solution for that is in section 8 lecture 118)
#### [Max/Min Width](https://www.w3schools.com/cssref/pr_dim_max-width.asp) & [Min/Max Height](https://www.w3schools.com/cssref/pr_dim_max-height.asp)
example :
```css
#myDiv{
 width:100%;
 max-width:300px;/*will prevent the element to have a bigger width then 300px*/
 min-width:100px;/*will prevent the element to have a smaller width then 300px*/
}
```
#### Font-Sizing
- its better not to use px when sizing font -  because it will stay permanent event if the browser setting gets changed
- use ```em``` Or ```rem``` for font sizing for scalability  
**em example**:
```html
<style>
p {
    font-size: 16px;
    line-height: 2em;
}

div {
    font-size: 30px;
    border: 1px solid black;
}

span {
    font-size: 0.5em;
}
</style>
</head>
<body>

<p>These paragraphs have a calculated line-height of: 2x16px = 32px.</p>
<p>These paragraphs have a calculated line-height of: 2x16px = 32px.</p>
<p>These paragraphs have a calculated line-height of: 2x16px = 32px.</p>
<div>The font-size of the div element is set to 30px. <span>The span element inside the div element has a font-size of 0.5em, which equals to 0.5x30 = 15px</span>.</div>
```
- if you prefer not to be confused by the relativity of the sizing when using **em** , you can use **rem** which always refer to the root element (html)
```html
<style>
html {
  font-size:16px;
}

div {
  font-size: 3rem;
  border: 1px solid black;
}

#top-div {
  font-size: 2rem;
  border: 1px solid red;
}

</style>
</head>
<body>

<p>The font-size of this document is 16px.</p>

<div id="top-div">
The font-size of this div element is 2rem, which translates to 2 x the browser's font size.
<div>The font-size of this div element is 3rem. It also shows that it does not inherit from its parent element font size.</div>
</div>

<p>The rem unit sets the font-size relative to the browsers base font-size, and will not inherit from its parents.</p>
``` 
## Which Unit Should I Choose
|Property   	|  "Recommended" Unit 	|
|---	|---	|
|  font-size (root element)	|   [-] / [%] |
|  font-size 	|   rem	|
|  padding + margin 	|   rem	|
|  border 	|  px 	|
|  width + height 	|   [%] / [vw/vh] depends on the scenario	|
|  min/max-width + min/max-height 	| [px]  	|
|  top+bottom+left+right 	|   %	|


#### Margin :auto to center element <a name="css.a.d"></a> [⬆️](#cssbasics)</a>:
- Note - that will only work for **block level element (inline-block won't work) with an explicit assign width**
```html
<div>
 <div class="myDiv">
   this is some centered element
 </div>
</div>
```
```css
.myDiv{
  width:100px;
  margin:0 auto;
}
```
- **inline-block can be centered using:** ```text-align```
```html
<body>
<div class="container">
  <div class="inline-block">
  <p>The content of the body element is displayed in your browser.</p>
  </div>
  <div class="inline-block">
  <p>The content of the body element is displayed in your browser.</p>
  </div>
  <div class="inline-block">
  <p>The content of the body element is displayed in your browser.</p>
  </div>
<div>
```
```css
.inline-block{
display:inline-block;
border:1px solid black;
width:10%;
}
.container{
text-align:center;
}

```
## Responsive Web Design <a name="css.a.e"></a> [⬆️](#cssbasics)</a>:
#### Mobile First
- Always Design for Mobile First - designing for mobile before designing for desktop or any other device (This will make the page display faster on smaller devices).
This means that we must make some changes in our CSS.
Instead of changing styles when the width gets smaller than 768px, we should change the design when the width gets larger than 768px. This will make our design Mobile First
#### which tools do we have
1. [**viewport meta tag**](https://www.w3schools.com/Css/css_rwd_viewport.asp) - no design changes. adjust site to device view port
2. [**Media Query**](https://www.w3schools.com/css/css_rwd_mediaqueries.asp) - change design depending on size
3. [**Clamp**](https://youtu.be/Qhaz36TZG5Y?t=265) - 

#### [viewport meta tag](https://www.w3schools.com/Css/css_rwd_viewport.asp)
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
- when using tablets and mobile phones, fixed size web pages are too large to fit the viewport of the device. To fix this,by default browsers on those devices scaling down the entire web page to fit the screen.
its not a perfect experience for mobile users and will make the user to zoom in to read properly.
therefore HTML5 introduced a method to let web designers take control over the viewport, through the <meta> tag.
- there is [**more attributes options**](https://developer.mozilla.org/en-US/docs/Mozilla/Mobile/Viewport_meta_tag) for this meta tag
#### [Media Query](https://www.w3schools.com/css/css_rwd_mediaqueries.asp)
-  @media rule that let you include a block of CSS properties only if a certain condition is true.
```css
/* when screen width is bigger then 600px*/
@media (min-width: 600px) {
    body {
        background-color: lightblue;
    }
}
```
- **cascading conditions**
```css
/*when screen width is 600px or larger AND the height is 800px or larger */
@media (min-width: 600px) and (min-height:800px){
}
/*when screen width is 600px or larger OR the height is 800px or larger */
@media (min-width: 600px) ,(min-height:800px){
}
```
- **Orientation: Portrait / Landscape** - Media queries can also be used to change layout of a page depending on the orientation of the browser.
```css
/*if the screen is 600px or wider and the user hold his device in the normal way (vertically)*/
@media (min-width: 600px) and (orientation: portrait) {
    #myDiv{
        display:block;
    }
}
```
- **order matter** - always include the media query by order
```css
/*
following order example is WRONG
it will cause only the 600px to be implemented
*/
@media (min-width: 800px) {
    #myDiv {
        font-size: 2rem;
    }
}
@media (min-width: 600px) {
    #myDiv {
        font-size: 2rem;
    }
}
/* CORRECT ORDER */
@media (min-width: 600px) {
}
@media (min-width: 800px) {
}

```
#### [Clamp](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp)
```css
/*The font-size of this text varies depending on the base font of the page, and the size of the viewport.*/
font-size: clamp(1rem, 2.5vw, 2rem);  /*clamp(MIN, VAL, MAX)*/
```
- [here you can find the right breaking points in order to cover more devices](https://www.mydevice.io/#compare-devices)

## Advanced Attribute selectors <a name="advancedattributeselectors"></a> [⬆️](#cssbasics)</a>:
- select element with certain attribute : 
```html
<input type="text">
```
```css
[type]{ color :red} /*all elements that as 'type attribute*/
```
- select element with specific attribute value : 
```html
<input type="email">
```
```css
[type="email"]{ color :red} /*all elements that as 'type' attribute that equal 'email'*/
```
- element with specific attribute value in a list : 
```html
<p lang="en-us en-gb"></p>
```
```css
[lang~="en-us"]{ color :red} /*all elements that as lang attribute that contain the value 'en-us'*/
```
## Styling Forms <a name="css.a.f"></a> [⬆️](#cssbasics)</a>:
- NOTE - there is an example of styling form in the css/Advanced/5.forms folder
#### The Input Default Outline
- certain inputs have a blue [outline](https://www.w3schools.com/Css/css_outline.asp) when they get focused
- in order to avoid that default style:
```css
.signup-form input:focus,
.signup-form select:focus{
    outline: none;/* PREVENT THE DEFAULT BLUE OUTLINE */
    background: #ccc;
    border-color:#ff5454;
}
```
#### restyling checkbox
- check has a special browser default property: ```  appearance: checkbox; ```
- in order to avoid the checkbox default style we can set it to **none** but it means that the 'x' sign will disappear also:
```css
/* RESTYLING CHECKBOX: */
.signup-form input[type="checkbox"]{
    width: 1rem;
    height: 1rem;
    vertical-align: bottom;
    /* this will let us override the checkbox style (and only the size) */
    -webkit-appearance: none;
    -moz-appearance: none;
    appearance: none;
    /*now we can also change the checkbox style (and not only the size)*/
    border:1px solid #ccc;
    background: white;
}
/*in order to notice if checkbox been checked or not:*/
.signup-form input[type="checkbox"]:checked{
    background: #ff5454;
}
```
#### form validation
- you can use the ```:valid  :invalid ``` pseudo selectors or do it via class addition
## Text & Fonts  <a name="css.a.g"></a> [⬆️](#cssbasics):
- fonts are divided to generic families. each generic family contain a group of font families
(for ex:Sans-serif is a generic family., Times new roman is a font family)
- if font family not specified in the css - the browser font-family default will be used
- if existing generic family specified - the browser font family default for that generic family will be used
- ```   font-family: "Montserrat", sans-serif; ``` - it means  - use "Montserrat" font-family. if not available - use the browser default font-family for the generic family sans-serif
- [the fonts that users most certain own by default can be found here](https://www.cssfontstack.com/) 
#### Import fonts with @import
instead of using html links for fonts:
```html
    <link href="https://fonts.googleapis.com/css?family=Anton" rel="stylesheet">
```
we can do it in the css
```css
@import('https://fonts.googleapis.com/css?family=Anton')
```
## Font Faces
- each **font family** can be displayed in a verity of ways by using the **font-weight** and the **font-style** properties
- if **font-weight** not specified - the **default** is : 400 or 'normal'.
- ```font-weight:bold``` is same as ```font-weight:700```
- if your using google fonts you need to make sure that you imported the needed weight and style:
```
<!-- the following link import the font-family Montserrat in the 400 & 700 italic versions
    <link href="https://fonts.googleapis.com/css?family=Montserrat:400,700i" rel="stylesheet">

```
```css
/*now i can use the following:
#myDiv{
font-family:"Montserrat"
font-weight:700;
font-style:italic;
}
```
#### [@font-face](https://www.w3schools.com/CSSref/css3_pr_font-face_rule.asp)
- you can define your own font with @font-face:
```css
/* DEFINE YOUR OWN FONT */
@font-face {
  font-family: "myFont";/*define your own name*/
  src: url('fonts/Montserrat-Regular.ttf');/*location of the local font file*/
  
}
/*to define a different version of the same font*/
@font-face {
  font-family: "myFont";/*define your own name*/
  src: url('fonts/Montserrat-BlackItalic.ttf');
  font-weight: 700;
  font-style: italic;
}
```
- the **font formats** files that are better to use are : **.woff** (great browser support, low weight file) , **woff2** (greater compression, smaller browser support, **ttf** also ok.
- [font-display](https://www.udemy.com/css-the-complete-guide-incl-flexbox-grid-sass/learn/v4/t/lecture/9615502?start=0) - determines how a font face is displayed based on whether and when it is downloaded and ready to use.
- [in case you want to serve an html page with font file embedded in it - read this article](http://stephenscaff.com/articles/2013/09/font-face-and-base64-data-uri/)
#### more core font&text properties
- [font-variant](https://www.w3schools.com/css/css_font.asp) - specifies whether or not a text should be displayed in a small-caps font.
- [letter-spacing](https://www.w3schools.com/cssref/pr_text_letter-spacing.asp) - define the spaces between the letters (in px/rem)
- [white-space](https://www.w3schools.com/CSSref/tryit.asp?filename=trycss_text_white-space) - define how white spaces is treated inside the elment
- [line-height](https://www.w3schools.com/cssref/pr_dim_line-height.asp) - specify the height of the lines (**NOTE** - recommended to use numbers  )
```css
line-height:2
```
- [text-decoration](https://www.w3schools.com/cssref/pr_text_text-decoration.asp)
```css
text-decoration:underline wavy red;
```
- [text-shadow](https://www.w3schools.com/CSSref/css3_pr_text-shadow.asp)

### [Font ShortHand](https://www.w3schools.com/cssref/pr_font_font.asp)
- we can assign all the font related properties into the font property:
```css
/*SHORTHAND ORDER:
1.font-style
2.font-variant
3.font-weight
4.font-size/line-height
5.font-family
*/
#myDiv{
font: italic small-caps 700 1.2rem/2 "myFont",sans-serif;
}
/*same as:*/
#myDiv{
font-style:italic;
font-variant:small-caps;
font-weight:700;
font-size:1.2rem;
line-height:2;
font-family:"myFont",sans-serif;
}
```

















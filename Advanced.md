# Css Advanced <a name="cssbasics"></a>☘️ 
> - [Background & Images](#css.a.a)
> - [Filters](#css.a.b)
> - [Sizes & Units](#css.a.c)
> - [Using Margin:auto to center element](#css.a.d)
> - [Box Model](#css.a.d)
> - [Display](#css.a.e)
> - [Pseudo Classes/Elements](#pseudpclasses)
> - [More Css Concepts](#css.a.f)
> - [Position](#css.a.g)
> - [z-index & Stacking Order](#css.a.h)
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
- ```<img>``` size defualt behavior - the image size set to the element will be the defualt image size. no matter if the image container is sized.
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
   this is some content
 </div>
</div>
```
```css
.myDiv{
  width:100px;
  margin:0 auto;
  background-color:red;
}
```




































equal style for chosen elements with the same Attribute
```html
<button disabled></button>
<p disabled></p>
```
```cs
[disabled]{
    color:red
}
```
when using selectors:
* use the dash convention (for x: 👍 "my-class"  instead of 👎 "myClass")
### selectors Priority from low to high:
1. universial (*)
2. tag /pseudo-elements (`<h1>`)
3. class/[pseudo-class](#css.pseudpclasses)/attribute 
4. id
5. inline styles (`<h1 style="color:red">`)
- otherwise if no selector specified the are lowerest priority rules which are (low to high):

* **-1. inhertitance**
* **0. browser default style**
## Inheritance <a name="css.a.b"></a>:
* elements inherite css rules from their parents (there are exceptions though), for exmaple
* **BUT inheritance is has below priority than the browser default style**
```html
<body>
<main>
<p>some text <p>
</main>
</body>
```
```css
main{
color:green;
}
body{
font-size:30px;
color:red;
}


```
#### in the example above the `<p>` will be with **30px ** because it inherit it from the **body** tag
#### but it will be with **green ** color because the `<main>` tag is closer to the `<p>` in the hierarchy 

## Combinators <a name="css.a.c"></a>:
#### NOTE - combinators may cause a little lower performance - use them wisely 
```css
/* Adjacent Sibling */
/*apply to p tags that come after h2 and share the same parent*/
h2 + p{
    color:green;
}
/*apply to p tags that come after h3 that comes after h2 and share the same parent*/
h2 + h3 + p{
    color:red;
}

/* <!--General Sibling--> */
/*apply to all p that has h2 before them event if not directly and share the same parent*/

h2 ~ p {
    color :green;
}

/* CHILD */
/* apply to all p tags that are direct child of div */
div > p{
    color:green;
}

/* Descendant */
/* apply to all p tags that are child of a div (event if not direct child)*/

div p {
    color: green;
}
```
## Box Model <a name="css.a.d"></a>: [⬆️](#cssbasics)
simply means that All HTML elements can be considered as boxes (with margin padding border in content)
full description here : [Box Model](https://www.w3schools.com/css/css_boxmodel.asp)
#### collapsing Margin
- when there are 2 elements next to each other and each one of them has margin - they will share only the margin of the biggest between them (element 1 has margin of 20px , element 2 has margin 30px , the margin that is shared between them will be 30px) 
#### default styling
each browser has has its own default styling to certain elements - for exmaple - by default the ```<body>``` tag has a default **margin** 
#### shorthand properties
```css
//the folowing shorthand
border-width:2px;
border-style : dashed
boarder-color :orange
//is equivalent to this:
border : 2px dashed orange;
```
#### Height&Width 
* Width -block level elements are set to 100% Width by Default
* height - when setting 100% - it will be 100% available height given by the parent (not necessarily 100% of the page)
#### box-sizing
* box-sizing - by default all element's width and height calculated by "box-sizing : content-box"
            which means width&height value do not include the **border+padding+margin**.
            we can set the following:
            ```css
            *{
                box-sizing : border box
            }
            ```
            in order to include also the padding&border  (but not the margin) into the calculation
            (using [*] and not [body] becuase body reset that behaviour becuase of the browser default styling behavior)
#### [Display](https://www.w3schools.com/cssref/pr_class_display.asp) <a name="css.a.e"></a>:
in html we have inline and block elements (for ex by default div =Block  , <a> =inline)
Display Values:
- Block  - take the full available width
- Inline - take only the width the content needs
- [Inline elements cannot get margin-top and margin-bottom, also padding-top/bottom has different effect etc.](https://www.udemy.com/css-the-complete-guide-incl-flexbox-grid-sass/learn/v4/t/lecture/9464830?start=0)
- None - removed from the document flow (but still exist in the DOM)
- inline-block - mix the behaviour , take only the needed width but still can get padding and margin etc.
###### Visibility : hidden
* NOTE - **If you only want to hide an element but you want to keep its place (i.e. other elements don't fill the empty spot), you can use** 

```css
visibility: hidden; 
```
#### NOTE! - be aware that there is extra empty character width effect that when there are spaces between elements which can cause sometimes unexpected behavior (please see video 38 in the complete css guid course / or the exmaple 9.diplay.html in this repo)

#### pseudo classes and elements <a name="css.pseudpclasses"></a>
- pseudo class (:) - let us define the style of special state of an element
- **:hover** - pseudo class
``` .a:hover { color:red } // anchor tag will be red when hovering with mouse```
- **:active** 
- pseudo element (::)- let us define the style of a specific part of an element
- **::first-letter -pseudo element
- **::first-line -pseudo element
``` p::first-letter { color:red }```
###### [::before and ::after](https://www.w3schools.com/cssref/sel_before.asp) - allows you to insert content onto a page from CSS (without it needing to be in the HTML). While the end result is not actually in the DOM, it appears on the page as if it is, and would essentially be like this:
```html
<body>
<p> paragraph text </p>
</body>
```
```css
p::after {
  content: "before paragraph text ";
  background-color: yellow;
  color: red;
  font-weight: bold;
}
p::after {
  content: "after paragraph text";
  background-color: yellow;
  color: red;
  font-weight: bold;
}
```

## More Concepts <a name="css.a.f"></a> [⬆️](#cssbasics)
- Combine Selectors
- Navigate Inside Page With Id
- Importants

##### Combine Selectors
we can use combination of selectors , for exmaple:
```css
//apply to all <div> <p> <h1> tags and my-class elements the following rules
div,p,h1,.my-class{
color:red;//(intead of applying it seperatly for each one) 
}
//apply to <a> elements that has the 'my-class' class the following rules
a.my-class {
}
// notice that Descendant Combinator is different:
//apply to elements with the 'my-class' and has a parent (no matter what level) that this <a>
a .my-class {
}
```
##### Navigate with Id
- you can navigate inside a page using Id selector, for example:
```html
<a href="#food">Navigate to food</a> <!-- will navigate to food section -->
.
.
.
<section id="food"></section>
```
##### Important!
- ```important!``` letting you to enforce css rules and give them the highest priority.
-try to avoid ```Important!``` because it mess the code.
- example:
```html
<div id="my-div">bla</div>
```
```css
div{
background-color:red !important;
}
#my-div{
background-color:black;
}
//without the important the background-color should be black
```

## [Position](https://www.w3schools.com/css/css_positioning.asp) <a name="css.a.g"></a> [⬆️](#cssbasics)  
- The position property specifies the type of positioning method used for an element.
### possible position values:
> ### **static** 
HTML elements are positioned static by default. <br> Static positioned elements are not affected by the top, bottom, left, and right properties. <br> **An element with position: static; is not positioned in any special way; it is always positioned according to the normal flow of the page**
> ### **fixed**
- An element with position: fixed; is **positioned relative to the viewport**, which means it always stays in the same place even if the page is scrolled. - The top, right, bottom, and left properties are used to position the element.
A fixed element does not leave a gap in the page where it would normally have been located (it gets out of the document flow).
> ### **relative**
- The element is positioned relative to its normal position, so "left:20px" adds 20 pixels to the element's LEFT position.
- **doesn't** gets out from the document flow
> ### **absolute**
- The element is positioned relative to its first positioned (not static) ancestor element
- An absolute element does not leave a gap in the page where it would normally have been located (it gets out of the document flow).
(if there isn't one - get positioned relative to the ```<html> ``` element
> ### **sticky**
- The element is positioned based on the user's scroll position
A sticky element toggles between relative and fixed, depending on the scroll position. It is positioned relative until a given offset position is met in the viewport - then it "sticks" in place (like position:fixed).
#### (there are position examples in 13.position.html)
## [z-index & Stacking Order](https://www.w3schools.com/css/css_positioning.asp) <a name="css.a.h"></a> [⬆️](#cssbasics)  
- the default z-index value of elements is auto (=0)
- **NOTE - in order to apply z-index on element - the element position should be different then static (default) <br> otherwise it will still be 0**
- Stacking context is created when applying **position: relative/sticky/absolute/fixed** together along with **z-index** and it defines the stacking behavior of the child elements along the z-index (full explanation here)[https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Positioning/Understanding_z_index/The_stacking_context]

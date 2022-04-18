# Css Expert <a name="cssexpert"></a>☘️ 
> - [Flexbox](#flexbox)
> - [Grid](#grid)
> - [Transform](#transform)
> - [Transitions & Animations](#transitionsandanimation)
> - [Future Proof Css](#futureproofcss)
> - [Responsive Web Design](#responsivewebdesign)
> - [Advanced Attribute Selectors](#advancedattributeselectors)
> - [Styling Forms](#stylingforms)
> - [Text & Fonts](#textandfonts)
# ===============================
## Flexbox <a name="flexbox"> </a> [⬆️](#cssexpert)
- [Flexbox Exercises](https://flexboxfroggy.com/)
- [Flexbox Playground](https://demos.scotch.io/visual-guide-to-css3-flexbox-flexbox-playground/demos/)  
#### Flex Container & Flex Items
- when applying ```display : flex``` on a container element - this **parent** become the **Flex Container**, the element children will be the **Flex Items 
##### flex Container Properties:
- [flex-flow](https://www.w3schools.com/cssref/css3_pr_flex-flow.asp) - shorthand property for **flex-direction** & **flex-wrap**
- [justify-content](https://www.w3schools.com/cssref/css3_pr_justify-content.asp) - aligns the flexible container's items on the **main-axis**
- [align-items](https://www.w3schools.com/cssref/css3_pr_align-items.asp) - aligns the flexible container's items on the **cross-axis**
- [align-content](https://www.w3schools.com/cssref/css3_pr_align-content.asp) - similar to align-items, but instead of aligning flex items, it aligns flex lines.

- **the default flex container props**: 
```css 
.flex-container{
  flex-wrap:no-wrap; 
  flex-direction:row;
}

```
##### flex items properties
- [order](https://www.w3schools.com/cssref/css3_pr_order.asp) - change order of the item, default value :0
- [flex](https://www.w3schools.com/cssref/css3_pr_flex.asp) - shorthand for: **flex-grow & flex-shrink & flex-basis**
- [align-self](https://www.w3schools.com/cssref/css3_pr_align-self.asp) - align item on the **cross-axis** (same as align-items but for specific item)
#### Main Vs Cross Axis:
- **main axis** is defined by flex-direction
- **cross axis** runs perpendicular (אנכי) to the main axis, therefore if your flex-direction (main axis) is set to row or row-reverse the cross axis runs down the columns.
![Main & Cross Axis Explained](https://github.com/henbarlevi/Styling-Wiki/blob/master/app/public/css/3.Expert/1.flex/main%26cross%20Axis.png) 
#### Flexbox and Z-index
- In the position module we learned that adding the **z-index**  to an element **only has an effect, if the position  property with a value different from static  was applied to this element**.
- One **exception** from this behavior is flexbox: Applying the **z-index  to flex-items (so the elements inside of the flex-container) will change the order of these items even if no position  property was applied**.

#### flex-grow & flex-shrink & flex-basis
##### (there are examples in the repo)
- flex-grow - define how item size should increase when there is more space available (default value:0)
- flex-shrink - define how item size should increase when there is more space available (default value:1)
- flex-basis - set the item width/height depend on the main-axis (if flex-direction:row will set the width, if column - the hegiht) (if height/width already set - will overwrite them)
- flex - flex is the shorthand to set the values for  **flex-grow & flex-shrink & flex-basis**
```css
.flex-item{
flex: /*flex-grow*/ 1 /*flex-shrink*/ 2 /*flex-basis*/ 30rem;
}
```
## Grid <a name="grid"> </a> [⬆️](#cssexpert)
#### grid size & cells amount
- [**grid-template-columns**](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-columns) - define grid columns amount & size
- [**grid-template-rows**](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-rows) - define grid columns amount & size
- [**repeat-template-area**](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-areas) - assign names to the cells in the grid
```css
#page {
  display: grid;
  grid-template-areas: "head head"
                       "nav  main"
                       "nav  foot";
  grid-template-rows: 50px 1fr 30px;
  grid-template-columns: 150px 1fr;
}

#page > header {
  grid-area: head;
}

#page > nav {
  grid-area: nav;
}

#page > main {
  grid-area: main;
}

#page > footer {
  grid-area: foot;
}

```
- [**grid-template**]() - shorthand for setting `grid-template-rows`, `grid-template-columns`, and `grid-template-areas`;
```scss
//grid-template: <grid-template-rows> / <grid-template-columns>;
  grid-template: 100px 150px / repeat(3, 1fr);
```
![image](https://user-images.githubusercontent.com/21140848/158052541-2455d0b3-56eb-4470-bdb9-baaedda0f1a3.png)

```scss
//grid-template: <grid-template-areas> <grid-template-rows> / <grid-template-columns>;
  grid-template: "a a b" 50px
                 "a a b" 100px  / 1fr 2fr 1fr;
```
- [**gap**](https://developer.mozilla.org/en-US/docs/Web/CSS/gap) - define x/y gaps between cells
- **repeat({number}/{size unit})** - can be used for define cells amount & size shorthand
- **minmax()** - can be used for cell min max size

- **fr** - size unit like px/%/em etc.
can be used for `grid-rows` and `grid-columns` values. It stands for “fraction of available space" 
(for ex: if grid contain 3 columns that each one is `1fr` - each fr is 33.3% from the whole space)
- **min-content** - represents the intrinsic minimum width of the content.
For text content this means that the content will take all soft-wrapping opportunities,
becoming as small as the longest word.
- **max-content** - represents the intrinsic maximum width of the content. 
For text content this means that the content will not wrap at all even if it causes overflows
- **auto-fit & auto-fill** - tell the browser to handle the column sizing and element wrapping for us
(we don't know how many items we will have)
```css
.container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
}
```
`auto-fill` FILLS the row with as many columns as it can fit.
`auto-fit` FITS the CURRENTLY AVAILABLE columns into the space by expanding them so that they take up any available space.
- **grid-auto-flow** - controls how the auto-placement algorithm works. specifying exactly how auto-placed items get flowed into the grid.
<br/> `row` – tells the auto-placement algorithm to fill in each row in turn, adding new rows as necessary (default).
`column` – tells the auto-placement algorithm to fill in each column in turn, adding new columns as necessary.

```
.container {
  display: grid;
  gap: 15px;
  grid-template: repeat(4, 1fr) / repeat(3, 1fr);
  grid-auto-flow: column;
}

#item3 {
  grid-area: 1 / 3 / span 3 / 4;
}
```
![image](https://user-images.githubusercontent.com/21140848/160829756-8021f6ca-67a3-4d86-b50f-ed826bd2ef20.png). <br>
`dense` – tells the auto-placement algorithm to attempt to fill in holes earlier in the grid if smaller items come up later.
```
.container {
  display: grid;
  gap: 15px;
  grid-template: repeat(3, 1fr) / repeat(3, 1fr);
  grid-auto-flow: dense;
}

#item1 {
  grid-column: auto / span 2;
}

#item2 {
  grid-column: auto / span 2;
}
```
![image](https://user-images.githubusercontent.com/21140848/160830094-5045db63-b33a-4c41-967b-d9c0eb38ae85.png)
- **[grid-auto-columns](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-auto-columns) & [grid-auto-rows](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-auto-rows)** - [implicit grid](https://css-tricks.com/difference-explicit-implicit-grids/)
- **[justify-items](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-items) & [align-items](https://developer.mozilla.org/en-US/docs/Web/CSS/align-items)** - aligns the items inside their grid areas on the inline/block axis. **[place-items](https://developer.mozilla.org/en-US/docs/Web/CSS/place-items)** is a shorthand for both
- **[justify-self]() & [align-self]()** - same as justify-items & align-items but for specific items. **[place-self]()** is a shorthand for both
- **[justify-content](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content) & [align-content]()** - defines how the browser distributes space between and around content items along the inline axis (justify) & block axis (align) of a grid container.
#### Specific cell location & size
- [**grid-column**](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-column) - shorthand for `grid-column-end` & `grid-column-start` specifies a grid item's size and location within a grid column
```grid-column: 1 / 3;``` means the cell will take width size of 2 columns in the location from line 1 to line 3
- [**grid-row**](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-row) - shorthand for `grid-row-end` & `grid-column-row`

## [Transform](https://www.w3schools.com/cssref/css3_pr_transform.asp) <a name="transform"> </a> [⬆️](#cssexpert)
- The transform property applies a 2D or 3D transformation to an element. This property allows you to rotate, scale, move, skew (להטות), etc., elements.
#### transform props 
- [rotate]() - **rotate element. by default will rotate around the Z axis**.
- [transform-origin]() - by default element will rotate around his center point. you can change it with transform-orign.
![example of transform-origin](https://github.com/henbarlevi/Styling-Wiki/blob/master/app/public/css/3.Expert/2.transform/packages/rotateZ%2Btransform-origin.png)
- [translate]() - **move the element** .i.e translateX - move the element in x Axis. <br> can use shorthand : ```translate(xAxis,yAxis)```
- [skew]() - skew the element(הטיה).by default will skew on the x axis. in order to skew it on the different X&Y axis : ```skew:(X,Y)```
- [scale]() - resize the element. by default will scale on both y&x axis (in order to keep aspect ration). if you want to scale on 1 axis use scaleX and scaleY
```css
#myElement{
     /*
        translateX - move the element in the x axis
        rotateZ(45deg) - can just write rotate(45deg)
        transform-origin - by default element will rotate around his center point. you can change it with transform-orign
     */
    transform: rotateZ(45deg) translateX(3.5rem) translateY(-1rem);
    transform-origin:top left/*you can also use rem and [%]*/
}
#myElement2{
    transform: skew(-20deg) scale(1.2) translateY(-1rem);
}

```
#### 3d Transformation
- by rotating the element on the x,y axis gives it a 3d rotation effect
- [perspective](https://www.w3schools.com/cssref/css3_pr_perspective.asp) - The perspective property defines how far the object is away from the user. So, a lower value will result in a more intensive 3D effect than a higher value. ** use px/rem units**
```css
/*you can give perspective to all of the childs container by using perspective prop*/
.container {
perspective:(30rem);
}
/*--- OR ---
give a specific element perspective by using the transform perspective function
*/
.container > item.1{
 transform: perspective(30rem);
}

```
- [perspective-orign](https://www.w3schools.com/cssref/css3_pr_perspective-origin.asp) - defines from which angle the user see the element. **This property must be used in conjunction with the perspective property!**
```css
.container {
perspective-origin:right;
}
```
[for deeper 3d animation understanding see to left overs videos of this module](https://www.udemy.com/css-the-complete-guide-incl-flexbox-grid-sass/learn/v4/t/lecture/9669550?start=0)
## Transition & Animation <a name="transitionandanimation"> </a> [⬆️](#cssexpert)
#### [Transition](https://www.w3schools.com/css/css3_transitions.asp)
- transitions allows you to change property values smoothly (from one value to another), over a given duration.
- the transition setting : ``` transition: <transition-property> <transition-duration> <transition-timing-function> <OPTIONAL transition-delay>```
1. transition-property - Specifies the name of the CSS property the transition effect is for .can be: ```all``` Or any other property
2. transition-duration - examples: 200ms | 0.5s 
3. transition-timing-function - examples : linear|ease|ease-in|ease-out|ease-in-out | [here is an helpful cheatsheet](https://easings.net/)
4. transition-delay - delay time before the transition starts. examples : 200ms | 0.5s 
```css
/*Transition : <property-to-transition> <time-of-transition>*/
.modal {
opacity:0;
transform:translateY(-3rem);
transition: opacity 400ms , transform 300ms;
 } /*let's assume all other needed props for the modal are declared*/
.modal--open {
 opacity:1;
transform:translateY(0);
}
```
#### Transition With Display
- you can't make any transition with display. even if you make the tranistion on other properties:
```css
/*WONT WORK:*/
.backdrop{
  display : none;
  opacity:0;
transition:/*won't work:*/ display 0.2sec , 
           /*also won't work because of the display*/opacity 400ms ;
 } 
.backdrop--open {
  opacity:1;
  display: block;
}
/*a workaround that will make it work will be to make the transition only on the opacity add the display:block by clicking through js and only after that add the .backdrop--open to the element (example is in the repo)
```
#### [Animation](https://www.w3schools.com/css/css3_transitions.asp)
- animation is a sort of transition but more complex
- first you need to the define the animation using ```@keyframes``` with the name of the animation. 
> you can define only 2 keyframes:
```css
@keyframes wiggle{
    from {transform: translateZ(-10deg);}
    to {transform: translateZ(10deg);}
}
```
> or make a more complex animnation using **multi keyframes**
```css
@keyframes colorful {
    0%   {background-color: red;}
    25%  {background-color: yellow;}
    50%  {background-color: blue;}
    100% {background-color: green;}
}
```
- then you set the animation on the element
- **animation : [animation-name] [animation-duration] [animation-timing-function] [animation-delay] [number-of-iterations] [animation-direction] [animation-fill-mode] [animation-play-state]**
```css
#myDiv{
animation: wiggle 5s linear 2s infinite alternate forwards;
}
```
##### animation & Js
- you can hook to animations events using js such as : [animaitonstart](https://www.w3schools.com/jsref/event_animationstart.asp), [animationend](https://www.w3schools.com/jsref/event_animationend.asp) and [animationiteration](https://www.w3schools.com/jsref/event_animationiteration.asp)
## Future Proof Css <a name="futureproofcss"> </a> [⬆️](#cssexpert)
#### Use the following Topics in order to make a future proof & scaleable css code:
- **Choosing Class Names** 
> 1. use kebab-case: Do: ✔️```main-header``` Don't:❌ ```mainHeader``` css is case insensetive  
> 2. name by feature and not by the style Do ✔️ ```.page-title``` Don't ❌ ```.title-blue```
> 3. [use the convention BEM](http://getbem.com/naming/) : 
```css
/*THE CONVETION : 
.<Block>__<Element>--<Modifier*/
.main-menu__item--big-size
.form { }
.form--theme-xmas { }
.form--simple { }
.form__input { }
.form__submit { }
.form__submit--disabled { }
```
- [css variables](https://www.w3schools.com/css/css3_variables.asp) - now variables can be declared also in css (but i prefer using them in scss)
- [Vendor Prefix] - use it to support older browsers and upcoming browsers. for ex:
```css
#myDiv{
/*in order to set display flex in older browsers*/
display : -webkit-box; /*support old safari browsers*/
display:-ms-flexbox;
display:-webkit-flex; /*support newer(upcoming) safari browsers*/
/*the normal syntax:*/
display:flex;
}
```
[online css prefixer](https://autoprefixer.github.io/)
- [@support](https://developer.mozilla.org/en-US/docs/Web/CSS/@supports) - will execute css code only of propety&value are supported by the browser
```css
@supports(prop:value) {
	/* more styles */
}
@supports (display: flex) {
	div { display: flex; }
}
```
- **polyfills** - js package that make css features be available in older browsers (**NOTE - js has to be loaded therefore it effects the performance of the page**) for ex: old browsers not supporting the rem size unit - there is a pollyfill that change all rem to px size.
- **Cross-Browser Inconsistencies** - each browser has its own default style to elements. therefore we might want to reset all styles by adding normalize.css package that reset all default styles (for ex. set all margin of elements to 0) or do it manually (for ex. in our project we set ``` *{box-sizing:border-box}```). **Note that normalize might add some extra usless size to the files because it reset a lot of elements and we might not need that.
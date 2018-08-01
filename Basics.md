# Css Basics  <a name="cssbasics"></a>☘️ 
> - [selectors](#css.a.a)
> - [Interval Observable](#css.a.b)
> - [Your Own Operator](#Rxjs.c)
> - [Builtin Operators](#Rxjs.d)
> - [Builtin Operators Part 2](#Rxjs.e)
> - [Subjects](#Rxjs.f)
> - [Hot Vs Cold](#Rxjs.g)
> - [Combine Observables](#Rxjs.h)
> - [Error Handling](#Rxjs.i)
> - [Migrate to V6.0+](#Rxjs.V6.0)
# ===============================



## Selectors  <a name="css.a.a"></a>:
#### <b>Universal Selector</b>
style on all the elements
```css
*{
    color:red;
}
```
#### <b>Element Selector</b>
equal style for chosen elements
```html
<h1>we are red</h1>
<h1>we are red</h1>
<h1>we are red</h1>
```
```css
h1{
    color:red;
}
```
#### <b>Class Selector</b>
equal style for chosen elements with the same class
```html
<h1 class="myclass">we are red</h1>
<p  class="myclass">we are red</p>
<b  class="myclass">we are red</b>
```
```css
.myclass{
    color:red;
}
```
#### <b>Id Selector</b>
style for element with the specific Id
#### <b>Attribute Selector</b>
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
* use the dconvetiontion (for x: 👍 "my-class" insteadofss")
### selectors Priority from low to high:
1. universial (*)
2. tag /pesudo-elements (`<h1>`)
3. class/pesudo-class/attribute 
4. id
5. inline styles (`<h1 style="color:red">`)
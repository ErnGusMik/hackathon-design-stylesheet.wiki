**All about buttons and links**
## Default
All buttons need to have the `btn` class for styles to work properly. This class is just the bare bones.
```html
<button class="btn">Sign Up</button>
```
## Hover effects
Hover colors are either the primary colour secondary colour.
```html
<button class="btn btn-hover-primary">Sign Up</button>
```
```html
<button class="btn btn-hover-secondary">Sign Up</button>
```
## Default filled
Filled buttons have a background colour and black contents. All filled buttons have hover effects. The default will turn its `background-color` to the primary colour.
```html
<button class="btn btn-fill">Sign Up</button>
```
## Filled colors
Filled buttons can also be either the primary or secondary colours. Hover effects are included.
```html
<button class="btn btn-fill-primary">Sign Up</button>
```
```html
<button class="btn btn-fill-secondary">Sign Up</button>
```
## Gradients
Buttons can also have gradient borders and content. The gradient is a `linear-gradient` from the primary colour to the secondary colour. The default has no hover effect.
```html
<button class="btn btn-gradient">Sign Up</button>
```
Gradient can also be applied only on hover.
```html
<button class="btn btn-hover-gradient">Sign Up</button>
```
## Disabled buttons
Disabled buttons will show a `not-allowed` cursor and be grayed out. No extra classes need to be applied.
```html
<button class="btn" disabled>Sign Up</button>
```
## On-click buttons
There is no special class for buttons when clicked, but placing a div with the class `spinner` in the button and setting the content of the button to transparent will do the trick. Do note that to apply this on-click, JavaScript will be required. <br />
The following demonstrates buttons with a spinner and content set to transparent. ** The `spinner` div needs to be empty! **
```html
<button class="btn btn-fill-primary transparent">
    Sign Up
    <div class="spinner">
    </div>
</button>
```
Here is an example with on-click functionality:
```html
<button class="btn btn-fill-primary" id="button-onclick">
    Sign Up
</button>
<script>
const button = document.getElementById("button-onclick")
button.addEventListener("click", () => {
    button.classList.add("transparent")
    const spinner = document.createElement("div")
    spinner.classList.add("spinenr")
    button.appendChild(spinner)
}
</script>
```
The same functionality works with the `btn-fill-secondary` class.

## Links
Links, by default, have the primary colour as their colour and have an underline on hover.
```html
<a href="#" class="link">Link to website</a>
```
They can also have a gradient on hover.
```html
<a href="#" class="link gradient-text-hover">Link to website</a>
```
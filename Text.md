**Text sizes, and colours**

## Default
**As of version 1.1.0, text styles have automatically been applied to all `p` (class `body-text`) and `h3` (class `subtitle-text`) elements.**<br />
No other text elements have default styles. Any class listed below can be applied to any text element, but the ones shown below are recommendations.

## Large titles
Large titles have a font size of 96px on desktop and half that for mobile, and have a gradient colour.
```html
<h1 class="large-title-text">Large impactful title</h1>
```

## Headings
Headings are white and have a font size of 62px on desktop and half that for mobile.
```html
<h2 class="title-text">Blog post title</h2>
```

## Subheadings
Subheadings are white and have a font size of 36px on desktop and half that for mobile.
```html
<h3 class="title-text">Blog post subtitle</h3>

## Body text
Body text is gray and comes in 4 different sizes: large, normal, small and extra-small. Large is 24px, normal -- 18px, small -- 14px and extra-small -- 8px for desktop and half that for mobile.
```html
<p class="bod-text-lg">Body text large</p>
<p class="bod-text">Body text normal</p>
<p class="bod-text-sm">Body text small</p>
<p class="bod-text-xs">Body text extra-small</p>
```

## Bold text
Bold text can be achieved using the `bold` class on any text element. (including links and buttons)
```html
<p class="body-text bold">This is bold text!</p>
```

## Gradient text
Gradient text can be achieved using the `gradient-text` class on any text element. (including links and buttons) <br />
```html
<p class="bod-text gradient-text">Gradient text</p>
<button class="btn gradient-text">Works anywhere!</button>
```
Gradient text on hover is available using the `gradient-text-hover` class on any text element. (including links and buttons)
```html
<p class="bod-text gradient-text-hover">Gradient text</p>
<a class="link gradient-text-hover">Works anywhere!</a>
```
**All about cards**

## Default
The class `card` needs to be applied to any card for basic styles. Other classes such as `card-large` or `card-small` need to also be added to complete styling. <br />
The card structure should look like this:
* `div` with class `card card-large/small`
    * `div` with class `card-image-container`
        * image with class `card-image`
    * `div` with class `card-content`
        * card title (`h3` recommended) with class `card-title`
        * card content (`p` recommended) with class `card-text`
        * `div` with class `card-tag-container` (optional)
            * Tags ([read more](https://github.com/ErnGusMik/hackathon-design-stylesheet/wiki/Tags))

## Card types
There are 2 types of cards -- large and small. Small cards have a small image and a short description. Large cards have an image (portrait preferably) with rounded corners. Large tags (`tag-lg`) are advised on large cards.

## Card image
Small card images will show up as a square, but with a sloped bottom. <br />
Large card images can be any shape, but portrait is preffered.

## Card content
Text in cards can be styled in any way, but using `card-title` and `card-text` is prefferd.<br />
Large card titles look best when bold. <br />
All text needs to be placed in the `card-content` div

## Tags
Tags can be placed anywhere in the `card-content` div. Read more about tags [here](https://github.com/ErnGusMik/hackathon-design-stylesheet/wiki/Tags)

## Example
Large card
```html
<div class="card card-large">
    <div class="card-image-container">
        <img alt="Demo image" class="card-image" src="https://images.unsplash.com/photo-1655149000742-602179feb1fd">
    </div>
    <div class="card-content">
        <h3 class="card-title bold">Card title</h3>
        <p class="card-text">
            A quick description goes here. Lorem ipsum dolor, sit amet consectetur adipisicing elit. 
            Totam exercitationem autem cupiditate dolorem temporibus similique explicabo tenetur assumenda? 
            Quo, ratione natus! Rerum, quibusdam repellendus vero placeat laborum est dolores quidem!
        </p>
        <div class="card-tag-container">
            <span class="tag tag-lg tag-yellow">tag1</span>
            <span class="tag tag-lg tag-blue">tag2</span>
            <span class="tag tag-lg tag-green">tag3</span>
            <span class="tag tag-lg tag-pink">tag4</span>
        </div>
    </div
</div>
````
Small card
```html
<div class="card card-small">
    <div class="card-image-container">
        <img alt="Demo image" class="card-image" src="https://images.unsplash.com/photo-1599009434802-ca1dd09895e7">
    </div>
    <div class="card-content">
        <h3 class="card-title">Card title</h3>
        <p class="card-text">
            A quick description goes here. 
            Lorem ipsum dolor sit amet consectetur adipisicing elit.
        </p>
        <div class="card-tag-container">
            <span class="tag tag-yellow">tag1</span>
            <span class="tag tag-blue">tag2</span>
            <span class="tag tag-green">tag3</span>
            <span class="tag tag-pink">tag4</span>
        </div>
    </div
</div>
````
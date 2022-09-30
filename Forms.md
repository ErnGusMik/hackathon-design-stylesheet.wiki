** Input fields, labels, messages, and more. **

## Default
By default, input fields have a white border, gray placeholder and white values. Inputs need to be styled with the `input` class, selects with `input-select` and textareas with `input-textarea`. Their borders turn the primary colour when clicked.
```html
<input class="input" type="text" />
<select class="input-select">
    <option>1</option>
    <option>2</option>
</select>
<textarea class="input-textarea">
```

## Input labels
Input labels need to be wrapped with the input in a div with the class `input-group`. Labels need to be pretty short to fit. Labels are gray and turn white when input is clicked.
```html
<div class="input-group">
    <input class="input" type="email" id="input-field">
    <label for="input-field">Email</label>
</div>
```
**Note: the input needs to be placed before the label!**

## Input messages
Input messages provide an opportunity to tell the user tips, success or fail messages. The messages are placed right below the input. <br />
There are 3 types of input messages -- normal, success and failed.
```html
<div class="input-group">
    <input class="input" type="text">
    <p class="input-message">Type the correct answer!</p>
    <!-- OR -->
    <input class="input-message-success" type="username">
    <p class="input-message-success">Username available!</p>
    <!-- OR -->
    <input class="input" type="password">
    <p class="input-message-failed">Incorrect password</p>
</div>
```
**Note: messages need to be placed under the input in the `input-group` class!!**

## Disabled/readonly inputs
`disabled` and `readonly` inputs are dark green with white contents. They can have a label and a message.
```html
<input class="input" type="text" disabled>
<input class="input" type="text" readonly>
```
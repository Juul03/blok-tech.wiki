# Component
The component that is progressive enhanced is the input of the form. There are 2 input types that will be discussed: file and text.

## HTML
In the HTML, the input type is described and matched with a label by same name and ID. This makes it possible for the user to fill in the form, eventho it is not styled at all.

```html
<form>
    ...
    <div>
        <label for="plantpic">Choose images<span class="required">*</span></label>
        <input type="file" name="plantpic" id="plantpic" accept="image/png, image/jpeg" required >
        <output></output>
    </div>

    <fieldset>
        <legend>Soil-type</legend>

        <div>
            <input type="checkbox" id="regular" name="regular" checked>
            <label for="regular">Regular</label>
        </div>

        <div>
            <input type="checkbox" id="perlite" name="perlite">
            <label for="perlite">Perlite</label>
        </div>

        <div>
            <input type="checkbox" id="succulent mix" name="succulent mix">
            <label for="succulent mix">Succulent mix</label>
        </div>

        <div>
            <input type="checkbox" id="else" name="else">
            <label for="else">Else</label>
        </div>

        <input type="text" placeholder="Which soil do you use?">
    </fieldset>
...
</form>

```
The HTML page looks like this, the feature still works!
<img src="https://github.com/Juul03/blok-tech/assets/118166691/698b8c1e-dac3-417a-b0cd-b02400b7aac2" width="25%" max-height="100px">

## CSS
The styling adds a little bit too the user experience. It is easier to see which label belongs too which input and the different questions are further apart form eachother to guide the user through the form more easily. Besides that, the required fields are marked with a colored star, which make those fields pop.

For the input field file, the button to upload an image has become bigger and has a "plus" sign in the middle that gives the user a clickable idea. Thereby makes the size of the object it easier to click on the button/ prevents miss clicks. 

For the input field range, the progressive enhancement styling takes into account 2 different browsers, Chrome and Firefox.  

```css
/* Add custom styling to range slider */

/* Styling for Chrome */
input[type=range]::-webkit-slider-thumb {
    -webkit-appearance: none;
    background-color:var(--brand-color);
    border-radius:50%;
    height: 30px;
    width: 30px;
    
    cursor: pointer;
    margin-top: -10px;
    margin-bottom: -10px;
}

/* Styling for Firefox */
input[type=range]::-moz-range-thumb {
    background-color:var(--brand-color);
    border-radius:50%;
    height: 30px;
    width: 30px;

    cursor: pointer;
}
```

## JavaScript
The Javascript adds two seperate additions to two different form inputs. 

The first input is the image file input. The Javascript makes it possible to have a preview of the selected images and makes it possible to delete them by a click on the preview picture.

The second component is the input field which appears when someone wants to fill in a custom soil. With Javascript, the input field is hidden by putting a css class on the inputfield. When the option "else" is selected, Javascript removes this class from the html element and the input field appears.

<img src="https://github.com/Juul03/blok-tech/assets/118166691/56b68ce5-3d4a-48b7-9bf2-518637904bd6" width="25%">

Note: In class I had heard that it was also possible to simulate this interaction with CSS, but unfortunately I did not succeed, which is why I solved it this way.

<img src="https://github.com/Juul03/blok-tech/assets/118166691/cd569eca-ec72-414c-95f5-062c3bf85f6e" width="25%">

## Learning improvememt
At first, I had put the css class by default on the inputfield (in the css file). This only resulted in the fact that when browser would not support Javascript or there is an error, the field will never be seen by the users. That is why I changed it to be put on the field when Javascript is in use succesfully to fully support the progressive enhancement.

### Old css - not progressive enhanced
```css
fieldset input[type=text] {
    display:none;
}

fieldset input[type=text].active {
    display:block;
}
```

### New css - Progressive enhanced with js
```css
fieldset input[type=text].hidden {
    display:none;
}

fieldset input[type=text] {
    display:block;
}
```

```js 
// Select whereby which option the input field should appear
const checkboxCustomSoil= document.querySelector('#else')

// Select the input field which should appear
const inputfieldCustomSoil = document.querySelector('fieldset input[type=text]');

// Add the class "hidden" (display:none) to not display the input when js is active
inputfieldCustomSoil.classList.add('hidden');

// function to make the input appear when "else" option is checked
const inputFieldAppear = () => {
    if(checkboxCustomSoil.checked) {
        console.log('it is checked');
        inputfieldCustomSoil.classList.remove('hidden');
    } else {
        console.log('it is not checked');
        inputfieldCustomSoil.classList.add('hidden');
    }
}

// when the "else" option is clicked, the function above is executed
checkboxCustomSoil.addEventListener('click', inputFieldAppear);
```
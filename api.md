# API's
An API is an access to the data that can be implemented somewhere else. For example, a list of footballers, cars, or even better; plants!

## Web API's
Welcome to the jungle of web API's! MDN offers an alphabetic list, from Apes till Xenops, which conducts over 500 API's (no, I didnt count, I just assumed). As a real Dora the Explorer, I went to this jungle with my map and found some of the most interesting API's, just before Sweeper did!

### MediaStream Image Capture API
The first API we find in the jungle is the image capture. This beast is still wild and unknown, they are still experimenting with this API in the browser to make it work. If this API turns out to work, it would be a nice addition to my plant app. This gives the user the opportunity to open his camera directly from the form and take a photo of their plant. This is kind of also the whole point why my upload feature is elaborated on a mobile device, so we definitly need this beast and add it to my collection!

_MDN.(2023). MediaStream Image Capture API. Accesed from [https://developer.mozilla.org/en-US/docs/Web/API/MediaStream_Image_Capture_API](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream_Image_Capture_API)_

### Notification API
While wandering through the jungle, suddenly the notification API popped up! For my application, it can come in handy, for example, by providing feedback on the upload form that has been submitted. In addition, the notification could play a role in further development of the application by sending the user a notification when a plant has been uploaded that meets his specific requirements.

_MDN(2023). Notification API. Accesed from [https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API](https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API)_

### URL API
I finally see the sun peaking through the jungle when suddenly an elephant changes the route! Oh no, it is the URL API! This API manipulates URL's by changing their properties, such as host and pathname. In my application, it would be nice to have a function that creates URL's from a standard format when people upload new plants. In this way, plants can be accessed on an consistent URL which is defined by a system, which prevents the application from getting a mess on all the routes.

_MDN(2023) URL API. Accesed from [https://developer.mozilla.org/en-US/docs/Web/API/URL_API](https://developer.mozilla.org/en-US/docs/Web/API/URL_API)_

### Bonus API: Drag and drop
Now that we are lost in the jungle, it could be great to be able to drag an drop myself on the map to the place I want. Wait, isn't that the drag an drop API over there? This API makes it possible to make object draggable and drag them to a droppable surface. For my application, this dragging and dropping could be a way to delete uploaded plants by dragging them into a bin. This API opens a new world to events that might be used in JS, such as drag, dragenter, dragstart and drop.

_MDN(2023) Drag and drop API. [https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API)_

## Chosen API - Notification
After my journey through the jungle, I decided to dive deeper into the Notification API. The code I used is from MDN and follows the step by step plan. I implented and customized the following code:

```js
//Function to ask for permission in the browser 
Notification.requestPermission().then((result) => {
  console.log(result);
});

//Notification itself
const img = "/to-do-notifications/img/icon-128.png";
const text = `HEY! Your task "${title}" is now overdue.`;'
const notification = new Notification("To do list", { body: text, icon: img });
```
MDN (2023) Using the notifications API. Accesed from [https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API/Using_the_Notifications_API](https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API/Using_the_Notifications_API)

To test if the API is working, I added it on my home page with a button that starts the permission request. I also changed the function to ES6 (instead of ES5).

```js
const agreeButton = document.querySelector('#agreebutton');
const permission = () => {
    console.log('clicked')

    Notification.requestPermission().then((result) => {
        console.log(result);
    });
}

agreeButton.addEventListener('click', permission);

const text = `Hey plantlover`;
const notification = new Notification("Plant Parents update", { body: text});
```
When I open my app now, the following happens:
1. Landing page (Home) has a button at the top which says "agree notification" (img1)
2. When users click on that button, permission is asked by the browser (img2)
3. If users agree to the notifications, the notification appears: 'Hey plant lover!'

It gives a little bit of a sketchy vibe and it is feeling a little like you are hacked when the notification pops up, so we need to find a better place to use the notification API, but for now, it is working!
### (Img1 - Agree notifications button) - (Img2 - Permission pop-up) - (Img3 - Notification appears)

<img src="https://github.com/Juul03/blok-tech/assets/118166691/ee4f8458-9c2f-422f-85c0-1f58efb2945a" width="25%">
<img src="https://github.com/Juul03/blok-tech/assets/118166691/a69e450d-6478-4c94-b30a-786d5aa2ceae" width="30%">
<img src="https://github.com/Juul03/blok-tech/assets/118166691/00169e7a-f1d4-4375-8391-106e27f089fa" width="40%">


This works! Now we can implement it on the right page on the right event. The idea is to send a notification when upload of the users' plant was succesfull. The user will be redirected to the succes page, but an extra notification can not do any harm. To send this notification when the page is loaded, the "load" event is used on the succes page. The following code asks the user for permission when the page is loaded, if the permission is granted, the notification will be send: "Hey plantlover, your plant is succesfully uploaded!"

```js
window.addEventListener("load", (event) => {
    console.log("page is fully loaded");

    Notification.requestPermission().then((result) => {
        console.log(result);

        if(result == 'granted') {
            const succesfullText = `Hey plantlover, your plant is succesfully uploaded!`;
            const notification = new Notification("Plant Parents update", { body: succesfullText});
        } else {
            console.log('notification denied')
        }
    })
  });

```
![image](https://github.com/Juul03/blok-tech/assets/118166691/041ca141-27d7-4e9c-bb0e-55a729bd9230)


## Third party API
To start of by getting to know third party API's, I tried to add a simple quote on the home page. This quote was just one object that was accessed through the weblink with the following code: 

```js
const quoteContainer = document.querySelector('main > q');

const fetchData = async () => {
    try {
        const response = await fetch('https://api.goprogram.ai/inspiration');
        var data = await response.json();

        let quoteOfTheHour = data.quote;
        quoteContainer.innerHTML = quoteOfTheHour;
  }
    catch{
        console.log('error')
    }
  }

  fetchData();
```

### The result
<img src="https://github.com/Juul03/blok-tech/assets/118166691/9e86bb35-5fc0-45b4-b80c-458c9f7f5d78" width="25%">


Now this is working fine, I got some time left and wanted to try a more complicated API. I thought it was a great idea to generate a random meme on the 404 page to brighten everyones day eventho the page they are looking for does not exist. A little more code was requested here, because the array with the memes was nested a little deeper than the quote API. I used the Math.Random function to get a generate a random number that corresponds to a random place, thus a random meme, in the meme-array.

```js
const memeContainer = document.querySelector('main > img');

const fetchDataMemes= async () => {
    try {
        const response = await fetch('https://api.imgflip.com/get_memes');
        const getMemes = await response.json();

        const allMemesData = getMemes.data;
        const allMemesArray = allMemesData.memes;

        const getRandomMeme = (array) => {
            const getRandomNumber = Math.floor(Math.random() * array.length);

            const randomMeme = allMemesArray[getRandomNumber];
            return randomMeme;
        }
        
        const resultOfMemeGenerator = getRandomMeme(allMemesArray);

        let memeUrl = resultOfMemeGenerator.url;
        memeContainer.src = memeUrl;      
  }
    catch{
        console.log('error')
    }
  }

fetchDataMemes();
```
### The result
When js is not enabled, there is a standard meme that is in the html as a fallback (progressive enhancement)
<img src="https://github.com/Juul03/blok-tech/assets/118166691/2446a199-7d3e-41c3-a15f-8c91afa7d5ea" width="25%">


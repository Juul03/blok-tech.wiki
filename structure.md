# Application Structure

The application allows the user to generate dynamic data by means of an upload form, which is then read out on various other pages within the application.

The most recent upload is shown on the homepage. To get the most recent upload, the following code is used:
```js
...
//The data of all plants is collected from te database into an array
const AllPlantData = await plantCollection.find({}).toArray();

//The collected data is filtered to get the most recent plant by getting the last upload (last item in the array)
const mostRecentPlant = AllPlantData[AllPlantData.length - 1];
...
```
The user can then go in two directions, view all uploaded plants, or upload a plant himself.

If the user wants to upload a plant, she will come to the form. There are a number of required fields and uploading an image is also supported with a preview. The entered plant information that the user has entered are all added to the database, the image is saved locally using multer and the data is saved to the database.

```js
// Multer: where to save uploaded files
const upload = multer({ dest: './static/uploadedplantimg' })

...
  plantimg = req.file
  planttype = req.body.planttype;
  height = req.body.plantheight;
  potdiameter = req.body.potdiameter; 
  repot = req.body.repot;
  sunlight = req.body.sunlightbrightness;
  water = req.body.waterammount;
  soiltype = req.body.soiltype;
  carelevel = req.body.carelevel;
  additionalinfo = req.body.additionalinfo;

  const formPlantData = {plantimg, planttype, height, potdiameter, repot, sunlight, water, soiltype, carelevel, additionalinfo}

  try {
    await sendData(formPlantData);
    res.redirect('/succes')
  } catch(err) {
    console.error("Something went wrong with sending data to the db", err);
  }
})

async function sendData(data) {
  try {
    const PlantData = client
    .db("plantparents")
    .collection("plantscollection");

    const uploadPlantData = await PlantData.insertOne(data);
    console.log("The plant is planted in the database!", uploadPlantData.insertedId);
  } catch (err) {
    console.error("Something went wrong with adding the plant to the database :(", err);
  }
}
...
```

## Route structure
To keep my code clean and readable, I sorted the routes in to two different categories: get- and postrequests. They also appear in this order in the code, above the get request, below that the post request.

## Visualized flow
![Flow](https://github.com/Juul03/blok-tech/assets/118166691/96688221-8731-410d-935f-8e39c40f9ae0)

## Future perspective
In an ideal world there should be consistency in entering the plant types. Some users will start with a capital letter, others will not, maybe they accidentally use too many spaces or someone only uses capital letters. It would be nice to equalize the data in the future by converting it to 1 format.

It is also not yet possible to upload multiple pictures. You can see them in the form, but only 1 picture is send to the database. In the future it would be great to get this working properly too.
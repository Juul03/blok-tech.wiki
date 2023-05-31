# Database Structure
My database is called "plantparents" like my app. Within this database is a collection called "plantscollection". This is the collection where all uploaded plants get send too.

<img src="https://github.com/Juul03/blok-tech/assets/118166691/0838a1b1-2684-44e8-be59-b1c87d320483" width="75%">

The datatypes that are used in the database are from the uploadform in the application and refers to the name of the input fields. These could be input types of file, text, range, radio, checkbox and textarea.

The input is requested with the following code:
```js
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

...
```
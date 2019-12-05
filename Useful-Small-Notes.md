**Please use the following style and formats to update the useful notes in order to document the learnings and matters needs extra attentions and share them among the team.**

Contain the following emoji to in the title line for each note when editing this page.

 1. :arrow_right: : new notes

 1. :heavy_exclamation_mark: : alert of problem needs to be solved

------------------------------------------------------------------------------------------------------------------
### :arrow_right: For Team Contribution: 

Steps to pull the latest repo from master node:

[Guide](https://blog.csdn.net/qq1332479771/article/details/56087333)

If you want to override your local change, while pulling the latest repo from the origin node,

you can simply do:

`git reset --hard`

`git pull`

### :arrow_right: Use Github raw content direct link:

Direct Raw Link Format:

> raw.githubusercontent.com/username/repo-name/branch-name/path

Ex:

`https://raw.githubusercontent.com/muyangguo/6242/master/Zillow-DataClean/zillow-neighborhoods.geojson`

```
var rawbase = 'https://raw.githubusercontent.com/';
var jsonloc = 'muyangguo/6242/master/Zillow-DataClean/zillow-neighborhoods.geojson';

$.getJSON(rawbase + jsonloc, function( data ) {
   console.log(data);
  //do what you want with data
});
```

### :arrow_right::heavy_exclamation_mark: Securely use the third party API

It is extremely important to secure the tokens not exposing to the public. However, I did not find some good practice that can easily ensure the security...

Without the REACT framework, we can only rely on Firebase and MAPBOX, the practice will be setting limits of the api token expose, by storing it in firebase database and allow authorized users to get. And restrain the URL when making MAPBOX API token only allowing the deployed web app URL...

[deck.gl mapbox token usage guide](https://deck.gl/#/documentation/getting-started/using-with-base-map?section=using-deck-gl-with-mapbox-gl-js)

A React version: However, we did not develop the app with REACT or used any frame ... We may consider migrate to REACT framework later once we come to the phase that it is a must. 

[env plugin setup guide](https://webpack.js.org/plugins/environment-plugin/)

### :arrow_right: A very easy to use customized alert pacakge, SweetAlert2

The project used this package to match the aesthetic style of the web page. It is highly customizable and responsive. 

[SweetAlert2](https://sweetalert2.github.io/)

One thing to notice is that SweetAlert2 makes easier to simply override the content style, just by adding an override to the `main.css` file. Ex:

```
/* alert text CSS */
.swal2-content{
  color:white !important;
}
```
The implementation can be viewed in the next section's code snippet. ⬇️ 

### :arrow_right: Check all the user profile inputs fields are filled without using php "submit" to avoid redirecting and use the SweetAlert2 plugin to fire alerts.

When designing the form with the submit button, instead using `type="submit"` use regular `type="button"` to avoid upon "submit" button pressed, the php redirecting. We do not need php to communicate the data, instead in the following updateUserProfile Function, we just need to get the input values and update to the firestore database. 


```
<button id="updatebutton" type="button" class="btn"  onclick="updateUserProfile()"><b>UPDATE !</b></button>
```

Function that I used to update UserProfile
```
function updateUserProfile() {

  //check all inputs are filled, this will exclude the message box input field if message box is also opened.
  //If at least one field is empty, the empty flag will become true, the "need to fill in all inputs" alert will be fired.

  var empty = false;
  $('input[type="text"]').each(function(){
    //check all the input text field except the message box text field
    if($(this).val() =="" && (this.id != "message")){
        // $(this).addClass("alert-field");
        empty =true;
        return true;
      }
  });
  // if empty is false, then fire complete alert
  if(empty != true){
    console.log('all fields checked');
    var user = firebase.auth().currentUser;
    var username, useremail, userphotoUrl, useruid;
    
    if (user != null) {
      username = user.displayName;
      useremail = user.email;
      userphotoUrl = user.photoURL;
      useruid = user.uid;  // The user's ID, unique to the Firebase project.
    }
    
    var userprofilename = $("#form-user-name").val();
    var usergender = $("#radiodivgender input[type='radio']:checked").val();
    var useridentity = $("#radiodividentity input[type='radio']:checked").val();
    var userlocation = $("#location-input-field").val();
    db.collection("users").doc(useruid).set({
      name: userprofilename,
      gender:usergender,
      id: useruid,
      type: useridentity,
      location: userlocation,
      email:useremail,
    })
    .then(function() {
        console.log("Document successfully written!");
    })
    .catch(function(error) {
        console.error("Error writing document: ", error);
        Swal.fire({
          position: 'top',
          icon:'error',
          background: `rgb(0,0,0,9)`,
          text: 'Server Error',
          confirmButtonColor: `rgb(0,0,0)`,
        })
    });
```


### :arrow_right::heavy_exclamation_mark: Need to integrate geoquery with firebase 

Seems like the firebase has new features allowing geoquery **within circle** this does not satisfy the project needs though:

[Natively only supporting the within circle query](https://medium.com/google-cloud/firebase-is-cool-geofire-is-just-awesome-b7f2be5e0f0f)

Other approach should be using pure javascript to write a **withinpolygon** funciton:

My tentative approach is:

- Fetch the Geojson with jquery using the url from github raw content direct url

- Get all the polygons, write a pure JS function to flag if the user location point is within the polygon. 

- If within the polygon, add the respective neighborhood id to the user profile, and upload to the user profile 
database. The function can only be called once when **update button** is clicked with fields filled by user. 

- So we could map the user to the regions, and later when querying the match, we could just query the region id attribute of the user.

[some stack overflow solutions](https://stackoverflow.com/questions/22521982/check-if-point-inside-a-polygon)

### :arrow_right: Mixed content error encountered and solved:

Basically this error is due to the mixed type of protocols HTTPS and HTTP, to avoid this, when adding the library, 
avoid the `https:` or `http:`, simply use the `//`, and let protocols automatically be set.  
```
<head>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
</head>
```
This line caused error, after dropping the `https:` it worked. 👍 

### :arrow_right::heavy_exclamation_mark: Need to upload the user profile images to firebase storage

[some stack overflow solutions](https://stackoverflow.com/questions/41214447/firebase-user-uploads-and-profile-pictures)

### :arrow_right: Deckgl class layers controller 

HTML Side Nav
```
    <div id="mySidenav" class="sidenav">
        <label class ="title">Control Panel</label>
        <a href="javascript:void(0)" class="closebtn" onclick="closeNav()">&times;</a>


        <a href="#" onclick="push_user_location()">show my location</a>
        <a href="#" onclick="push_uber_data()">show traffic layer</a>
    </div>
```
CSS Side Nav

```
.sidenav {
  height: 40%;
  width: 0;
  position: fixed;
  z-index: 1;
  top: 80;
  left: 0;
  background-color: black;
  overflow-x: hidden;
  transition: 0.1s;
  padding-top: 60px;
  opacity: 0.8;
}

.sidenav a {
  padding: 8px 8px 8px 32px;
  text-decoration: none;
  font-size: 20px;
  color: #818181;
  display: block;
  transition: 0.1s;
}

.sidenav a:hover {
  color: #f1f1f1;
}

.sidenav .closebtn {
  position: absolute;
  top: 0;
  right: 10px;
  font-size: 36px;
  margin-left: 50px;
}

.sidenav .title {
  position: absolute;
  top: 12;
  left: 10px;
  font-size: 24px;
  margin-right: 10px;
  color:white;
}
@media screen and (max-height: 450px) {
  .sidenav {padding-top: 15px;}
  .sidenav a {font-size: 18px;}
}
```

Deckgl Class

```
const INITIAL_VIEW_STATE = {
    latitude: 37.7549,
    longitude: -122.4194,
    zoom: 12,
    bearing: 0,
    pitch: 30,
};
const mapboxgl_accessToken = '<mapbox key token>';

//default layer
const mylayers = [
  new deck.GeoJsonLayer({
    id: 'Neighborhoods',
    data: Neighborhoods,
    // Styles
    filled: true,
    pointRadiusMinPixels: 2,
    opacity: 1,
    pointRadiusScale: 200,
    getLineWidth: 20,
    getLineColor: [128,128,128,200],
    getElevation: 30,
    getRadius: f => (11 - f.properties.scalerank),
    getFillColor: [169, 169, 169, 180],
    // Interactive props

    //This is the props when you click on a region
    pickable: true,
    autoHighlight: true,
    onClick: info => info.object && alert(`${info.object.properties.name} (${info.object.properties.city})`)
  }),
];

```


Default deckgl layers construct:
```
const deckgl = new deck.DeckGL({
  container: 'container',
  map:mapboxgl,
  // // Set your Mapbox access token here
  // //Extremely Important, Create your Mapbox account, and use the API KEY generated. Fees will occur if exceeding the free tier limits
  // //////////////////////////////////////////
  mapboxApiAccessToken: mapboxgl_accessToken,
  // //////////////////////////////////////////

  // //I have set the layer correctly with the geo info for SF, so in testing, no need to use MAPBOX to show the underlying map
//   latitude: 37.7749,
//   longitude: -122.4194,
//   zoom: 11,
//   bearing: 0,
//   pitch: 30,
  initialViewState: INITIAL_VIEW_STATE,
  layers: mylayers,
});
```


Function that I used to push new layers

```
var layer_add_1 = [];
var layer_add_2 = [];
function push_user_location(){
  const user_location_layers = [];
  var user = firebase.auth().currentUser;
  var useruid = user.uid;
  var docRef = db.collection("users").doc(useruid);
  docRef.get().then(function(doc) {
    if (doc.exists) {
        // document.getElementById("match-button").removeAttribute('hidden');
        console.log('pushing user location')
        var data = doc.data();

        var coords = [data["coordinates"]["longtitude"],data["coordinates"]["latitude"]];
        user_location_layers.push(      
          new deck.ScatterplotLayer({
          data: [
            {position: coords, color: [250, 0, 0], radius: 150}
          ],
          getPosition: d => d.position,
          getRadius: d => d.radius,
          getFillColor: d => d.color,
          
          opacity: 0.3
        }),
      
        new deck.IconLayer({
          id: 'icon-layer',
          // data: icons,
          data: [
            {position: coords,color: [250, 0, 0]}
          ],
          pickable: true,
        // iconAtlas and iconMapping are required
        // getIcon: return a string
          iconAtlas: 'images/icon-atlas.png',
          iconMapping: ICON_MAPPING,
          getIcon: d => 'marker',
      
          sizeScale: 15,
          getPosition: d => d.position,
          getSize: d => 5,
          getColor: d => d.color,
          // onHover: ({object, x, y}) => {
          // const tooltip = `${object.name}\n${object.address}`;
      
          
        }),

        )
        var new_layer = user_location_layers.concat(mylayers);
        layer_add_1 = user_location_layers;
        console.log(layer_add_1)
        deckgl.setProps({layers: new_layer});
        return true;
    } else {
        // doc.data() will be undefined in this case
        console.log("No such document!");
    }
}).catch(function(error) {
    console.log("Error getting document:", error);
});

  // console.log(useruid)
  
  // console.log(user_location_layers)
  
};
```


```

const uber_data = 'https://raw.githubusercontent.com/MUYANGGUO/6242/master/Uber-DataClean/Uber_Speed_Data/uber_traffic_data.json'

function push_uber_data(){

const uber_layer = [];

uber_layer.push(
  new deck.LineLayer({
    id: 'line-layer',
    data: uber_data,
    pickable: true,
    getWidth: 2,
    getSourcePosition: d => d.start,
    getTargetPosition: d => d.end,
    getColor:function(d){
      if(d.speed>45)
      return [255,0,0];     
      else if(d.speed>35)  
      return [255,64,0];
      else if(d.speed>30)  
      return[255,128,0]  
      else if(d.speed>25)  
      return[255,145,0]  
      else if(d.speed>20)  
      return[255,191,0]  
      else if(d.speed>15)  
      return[255,255,0]
      else 
      return[0,255,255]}  
       }   
))

var new_layer = uber_layer.concat(mylayers).concat(layer_add_1);

deckgl.setProps({layers: new_layer});
};



```

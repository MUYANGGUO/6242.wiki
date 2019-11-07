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


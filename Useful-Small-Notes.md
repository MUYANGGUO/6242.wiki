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

### :arrow_right: Securely store the tokens in .env

It is extremely important to secure the tokens not exposing to the public.

[deck.gl mapbox token usage guide](https://deck.gl/#/documentation/getting-started/using-with-base-map?section=using-deck-gl-with-mapbox-gl-js)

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
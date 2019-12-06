
## :arrow_right: Account authorization

> ❗️ Note : To perform the followings, you need an administrator role/ modifier role to the project, please contact MUYANG GUO,
(muyangguo@gmail.com), provide your email address, to ask for access.

## :arrow_right: Initialize a firebase project

[Set Up Guide](https://firebase.google.com/docs/web/setup)

## :arrow_right: Install firebase CLI

I recommend use `npm` to install the firebase CLI, it is very easy with one single line. 

`$ npm install -g firebase-tools`

Detailed installation guide can be found here: [Installation Guide](https://firebase.google.com/docs/cli)

After installation ,to use:

cd to the root directory of the javascript project

`$ firebase login`

This will prop a browser window to authenticate you.

After logging in  

`$ firebase serve --only hosting` 

**note that only authorized user can use this feature. To open the local host with firebase, your account needs to be added as a type of administrator role to the project.**

This will open a local host, and will give you the link to start local development for the web

To deploy the web to firebase,

`$ firebase deploy`

Note that if the `firebase.json` is not in the folder, you will need to `$ firebase init` to initialize the project, and follow the guides showing above to finish the steps. 

:bangbang: `$ firebase deploy` **can only be used when the commit is viewed and checked by all the group members to avoid unexpected charges from hosting and unfixed bugs that may cause problems**

## :arrow_right: Currently Hosted Website:
["Hood---Mate V1"](https://project-54404.firebaseapp.com/)


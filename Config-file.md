**Name:** config.js
**Location:** In the same directory as app.js

Configuration file structure:

```
module.exports = {
    title: "Absinthe", //Page title
    port: 3000, //Port
    mongodb_url: 'mongodb://localhost:27017/absinthe', //mongodb connection string
    imgpath: '/img/', //Absolute path to store the images in
    thumbsize: 200, //Width and height of thumbnail in pixels
    admins: ["f8sd9fsdjvxc9239fsds", ] //Array of IDs of accounts with administrative rights
};
```
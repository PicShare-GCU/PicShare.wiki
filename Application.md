
<img width="90%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/389353c9-7a2e-424f-94fa-f36bac8de682">


### The picture above is the main screen of our app, which consists of Home, Community, and Information


***


# 01 Information

## JoinActivity.java

<img width="80%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/7a15ce17-3ef9-4f5f-a773-0573a4854382">

**You can register as a user using Firebase Authentication.**

If you enter <Nickname, Email, Password> and click the "Sigh up" button, the user's information is saved in `UserModel` and the `UserModel` is saved in Firebase firestore.

If registration is successful, the screen will move to the login screen.

* ### createUserWithEmailAndPassword
  * Create a user account by signing up with your email and password

* ### UserModel

  * |variable|function|
    |---|---|
    |`userName`(String)|User's nickname|
    |`userEmail`(String)|User's email|
    |`userId`(String)|User's unique ID|

## LoginActivity.java

<img width="90%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/b449002d-ecef-4290-a188-ef12a5d15a64">

**Users with an account can log in by entering their email and password.**

If the login is successful, the user's profile is displayed.

If you log out, will be returned to the first screen.

* ### signInWithEamilAndPassword()

  * Login with email and password



# 02 Community

<img width="90%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/33d1ed5e-7fac-4aaa-91a3-b70d99edc1fa">

## BoardActivity.java

<img width="25%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/82528c46-fa08-4f91-8c72-cbc797427d89">


**As the main screen of the community, there is a category where you can choose the base of your cocktail. And it shows the latest posts.**

* ### private void EventChangeListener()
  * Sort and load posts saved in firestore in order of latest, and save the loaded data in `BoardModel`. 

  * Passing this `BoardModel` to the recyclerview adapter(`MyRecyclerAdapter`).

* ### BoardModel

  * |variable|function|
    |---|---|
    |`boardTitle`(String)|Title of the post|
    |`boardName`(String)|Nickname of the user who wrote the post|
    |`boardId`(String)|The post's unique ID|
    |`boardContent`(String)|Content of the post|
    |`boardImageUrl`(String)|The Uri of the photo uploaded to the post|
    |`boardCategory`(String)|Category to which the post belongs|
    |`boardDate`(long)|Time the post was made|
    |`boardEmail`(String)|The email of the user who wrote the post|
    |`boardRealDate`(String)|Date and time the post was created ("yyyy-MM-dd hh:mm" format)|
    |`boardAlcol`(String)|The name of the liquor used in the cocktail recipe in the post|
    |`boardWrittenUserID`(String)|Unique ID of the user who wrote the post|

* ### MyRecyclerAdapter
  * Create the item view layout of the recycler view. Here, the post's photo, title, category, and date are displayed.
  * Use adapters to efficiently reuse item view objects.
  * When implementing an adapter, you must override three key methods:
    * **`onCreateViewHolder()`** : The recycler view calls this method whenever it needs to create a new view holder. This method creates a view object using the item view layout. Then, the view object is put into the newly created view holder object and returned.
    * **`onBindViewHolder()`** : A recycler view calls this method when it connects a view holder with data.
    * **`getItemCount()`** : Returns the number of items managed by the adapter. This method is used when the recycler view needs to know the number of items managed by the adapter.

## PostActivity.java

<img width="25%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/cb652fdc-d8ef-411e-af93-5be287e10229">


**Logged in users can write posts.**

When a user writes about a cocktail recipe, he  must write the title, content of the recipe, and the name of the representative liquor included in the recipe.

And the user has to select which category his recipe belongs to and upload a representative picture.

* ### public void SelectCategory()
  * A function to help select a category. If a category is selected, the category is stored in the `postCategory` variable.

* ### private String getTime()
  * Get the current time in "yyyy-MM-dd hh:mm" format.
  * Return : realDate (String)

* ### public void loadName()
  * Get name data with ID equal to unique ID of currently logged in user from Firebase's Reacttime Database
  > Pass the name data to the `savaData()` function using SharedPreferences.

* ### public void saveData()
  * Store user-created post information in Firebase's firestore using HashMap.



# 03 Home

# 01 Meaning of 'PicShare'
<img width="30%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/648e0d99-5882-4dd4-9489-383968f5a5c7">

#### 'PicShare' is a compound word of 'picture' and 'share'.
#### This word implies two functions: 
> * The function to recognize liquor by taking a picture
> * The function to create a community and share your own cocktail recipe.

# 02 Motivation
Due to COVID-19, 'Homsul' and 'Honsul' have become a culture, and the heat has not cooled down until now. ‘Hometending’, where you enjoy cocktails at home, is also popular.

According to this trend, the gift of high-end liquor is also increasing, but in the case of cocktail beginners who do not have liquor-related knowledge, there are cases where they do not know what kind of liquor they received as a gift. If the name of the drink is in the language of another country, they may be put in a situation where they cannot even search.

On the other hand, there are cases where people are interested in cocktails but are not willing to make them, because the types of liquor used in cocktails, such as whiskey, are more expensive than soju and beer. Of course, cocktails can be made with soju and beer, but most people have a preconceived notion that cocktails are made mainly with whiskey or liqueur.

In short, people don't know the various cocktail recipes. For these reasons, the entry barrier for ‘Hometending’ can be high.

So, we wanted to create an application where you can easily find the liquor you want to know about and share recipes for various cocktails.

######  _(Homsul: liquor drunk at home)_

###### _(Honsul: drinking liquor alone)_

###### _(Hometending: Home + Bartending)_

# 03 Goal
 1. Lowering the barriers to entry into cocktails

 2. Forming an online cocktail community suitable for the MZ generation who pursues the latest trends and unique experiences

# 04 Introduction
The PicShare Project is a community app that recognizes liquor with a camera and tells you how to make a cocktail containing that liquor. That is, cocktails containing the corresponding liquor are introduced (Output) through liquor recognition (Input). In addition, this project has a communication function, so you can post your own cocktail making method, and you can easily find what you want by analyzing reviews with 'category classification according to taste'. The core technologies used in this project are computer vision and natural language processing.

PicShare makes it easy to know the liquor you have been gifted and the liquor you do not know well, and informs you of the recipe containing the liquor, making it easy to access cocktails with a high barrier to entry. In addition, the communication function enables smooth communication between people who have the same hobby.

The composition of this project is divided into three categories: liquor recognition, review analysis, and community. We used the liquor product image dataset, which is public data provided by AIHub, and built a test dataset through crawling to check performance in real life. The liquor recognizer is a machine learning model consisting of a two-stage structure of detector-classifier, and YOLOv5 was used as an object recognition model. For review analysis, we collected taster data with keywords for each taste using selenium. After analyzing morphemes using KoNLPy's Komoran library, TF-IDF was calculated. An SVM classifier model was used to classify categories according to taste.


# 05 Flow

* ###  Liquor Recognition
<img width="100%" alt="flow1" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/72b409ea-629e-4c7e-a96c-a0a76b211ab1">

* ###  Comment Analysis
<img width="100%" alt="flow2" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/13196e1c-367a-4416-ad3c-9fef774b23d8">

* ###  Community
<img width="100%" alt="flow3" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/698e1067-24aa-4447-baa8-d96d9f0c7b2e">

# 06 Member

|Name|고창인|유지나|전효빈|
|------|------|------|------|
|E-mail|kci1761@naver.com|gnaryu@naver.com|im210312@naver.com|
|Role|Liquor Recognition|Comment Analysis|Development Application|

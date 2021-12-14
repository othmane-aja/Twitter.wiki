# In this doc we will descripte our entities 
## Entity USER 

* ID Type LONG 
* USERNAME Type String 
* PASSWORD Type String Hashed 
* EMAIL type String 
* Posts type set of posts

## Entity TWEET
* ID Type LONG 
* CONTENT type STRING 
* lISTOFHASHTAGS type set of hashtags
* AUTHOR type USER
* DATEOFCREATION type DATE

## Entity HASHTAG
* ID Type LONG 
* NAME type STRING 
* lISTOFPOSTS type set of posts


 
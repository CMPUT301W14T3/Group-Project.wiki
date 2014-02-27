### Questions to be Answered:

Q. Can the comment author change the geo location of a comment after the comment has been created and a location has been set for that comment.


### Answered Questions:

#####Comment Related

Q. If you change your username, can you edit comments made under your previous username? If not, can any user who takes on your previous username edit those comments?  
A. I would say you don't have to support that. I might consider an identity to be a device/username combo, or a secret token username combo. Only those with the token could edit the page. But nonetheless it is up to you.

Q. If a phone connects to the internet and starts to load the latest comments but loses internet again before it finishes loading all the new comments what should happen? Should the ones we did get be displayed or thrown away and try again when a new connection is established?  
A. You should show the newest of whatever you know is corruption free. If the comments are independent of each other then this isn't a problem.

Q.when a user chooses to change their username it sounds like this only affects their future posts? As then they could keep their old posts anonymous?  
A. Yes, if they disclose information in their old usernames then too bad. The damage has been done and everything has mirrored it. Change your username and move on.

#####Elastic Search Related

Q. Are we permitted to use geo point queries with ElasticSearch?  
A. Yes.

#####Geo Location Related

Q. By location do you mean coordinates or an actual place with a name?  
A. a Geo location. Somewhere on earth.

Q. What options should exist for a user changing locations? Should their options only include locations associated with existing comments?  
A. Authors can set their geo-location to anywhere they want. You might show coordinates, you might show a map, you show some prior locations.

Q. How accurate should the location information of the comment be? Should we map the GPS coordinate to an exact street address if possible, or would the city of the coordinate be sufficient?  
A. This is a location:  
LocationManager lm = (LocationManager)getSystemService(Context.LOCATION_SERVICE);  
Location location = lm.getLastKnownLocation(LocationManager.GPS_PROVIDER);  
double longitude = location.getLongitude();  
double latitude = location.getLatitude();  

Q. When a user is viewing a comment of any type should the geo location for the comment be somehow visible to the user?  
A. You don't have to show the location to the user yet.


#####Picture Related

Q. Is there a size limit to the attached picture?  
A. If you're using elastic search? Yes. 100kb. You'll have a tough time with anything larger.  
If you're using another picture hosting service? No.

Q. Sort by picture file size?  
A. They should be sorted by picture location (proximity). Also one might just want to see comments with pictures shown first. Then you could sort by picture then by date.

Q. does each picture have its own location as well?  
A. No, location is for comments. picture location can be the comment that has it.

Q.How does one sort by picture, how is pic > pic1? I don't mean to say 'how do I do this' so much as based on what context are pictures rated.  
A. Sort on two attributes picture and date or picture and distance

Q. Can pictures only be added when creating a comment or also when editing one.  
A. "As a user, I want to attach a picture to my comment." - anytime

#####Saved Comments Related

Q. The user wants comments he/she's read to be locally cached so that they can be read later, but it could become quite cumbersome to attempt caching every single thing they look at(plus it seems it would defeat the purpose of a "read later" feature). Say they click on a top comment and see all of the sub-comments, should we cache only the top comment, or all sub-comments as well? What criteria should we use for caching?  
A.  
1. Passive caching -- anything you clicked on and its subcomments should be immediately cached and stored. If I click the back button and come back, what was available before should be available now.  
2. Active read later. I should be able to indicate I want to read it later. This could be as simple as refreshing the cache with the comments or it could permanently save it. None the less, I should be able to actively mark a comment and its transitive children as read for later. It doesn't have to be everything. 4 or 5 deep might be enough.

Q. 2. What criteria should we use for when to remove read comments from the cache(if ever)?  
A. 2.  [If I was not an expert I would not be able to answer this question] Choose a method of caching that makes the app usable offline. Consider deleting the oldest to enter the cache first. Least recently used doesn't make sense that much since I might not have read it yet. http://en.wikipedia.org/wiki/Cache_%28computing%29 http://en.wikipedia.org/wiki/Web_cache

#####User Related

Q. Do users have to login or register/create any sort of account to use the app?
A. No

Q. Should author usenames be unique?  
A. No


Extracted an interface from the ElasticSearchResponse class. This refactoring was done so that we can use the extracted interface to test elastic search operations better by creating mock methods that we build ourselves and have control what is outputted. Using elastic search methods we build ourselves we will be able to check exactly what should be the result when using elastic search.  
Commit: https://github.com/CMPUT301W14T3/Group-Project/commit/0404e5ec94479655d25c6d78e7177a82c517de84


Removed unneeded code that was responsible for sorting the topic comments. The refactoring was done so the code looked more clean and less cluttered by delegating the sorting responsibility to the elastic search operations class. Also in the elastic search operations class we removed the different get topics by different sort option and replaced it with one single method that will change the query based on sorting instead of 5 different methods for each sort option.  
Commit: https://github.com/CMPUT301W14T3/Group-Project/commit/9311ed848bda195e0f91ee78f3b6b1bfe7f23be0

Removed the user model and put its repsonsibilities in the commenter model. The refactoring was done since both the user and commenter had almost identical responsibilities, so combining the responsibilites made the code look nicer and removed a unneeded duplicate object. Now the user controller modifies the commenter model instead of the user model and commenter now has methods to get current user name and id (repsonsibilities from user model).  
Commit: https://github.com/CMPUT301W14T3/Group-Project/commit/3b1b38ef6d76f80cb2160d30b65f263892699d45

###Jdeodorant:  

####God Class:  
#####DONE:  
MainActivity: there are a lot of responsibilities on the main activity class that should not really be there so a new class was created as a controller for the main activity and reduced the amount of code in the main activity.  
Commit: https://github.com/CMPUT301W14T3/Group-Project/commit/1855c2a6a86432fae7e6b62f81144348ae8f1b10

#####NOT DONE:  
TopicListActivity: creates a new class for one method  
EditPageActivity: creates a new class for one method  
CommentPageActivity: creates a new class for one method and makes code more complicated  
ReplyViewAdapter: creates a new class which makes it more complicated  
Comment: creates a new class for only date formatting.  
CommentViewAdapter: creates a new class which makes it more complicated  
GeolocationController: creates a new class for one method  
FavoriteController: creates a new class for one method  
CacheController: creates a new class for one method  
Commenter: duplicates the commenter class as a similar class  
UserContoller: creates a new class for one line.  
CommentController: creates a new class for only couple lines of code.  
ThreadController: creates a new class for replacing a couple lines of code.  

####Long Method:  
#####NOT DONE:  
saveProfileImg(), saveProfile(): can't do this refactoring since we need elastic search to update but refactoring makes this more complicated.  
CacheActivity, FavoriteActivity viewadapter(): just expands the code even more.  
Comment dateDisplay(): created another method which expanded uneeded code.  
EditPageActivity, ProfileViewActivity, TopicListActivity, CommentPageActivity ActivityOnResult(): this is part of activity's implemented methods  
FavoriteController addToFav(): creates methods that are unneeded to post onto elastic search.  
FavoriteController removeToFav(): creates a new method that is duplicate of another method  
CacheController addToCache(): creates method with duplicate code that are unneeded to get from elastic search.  
UserController createProfile(): Adds unneeded elastic search method.  

####Feature Envy:  
#####DONE:  
collapseAll(): moved the method so that it fits better since the method is for collapsing that view adapter so the method associated with the replyviewadapter gets moved in the class.  
Commit: https://github.com/CMPUT301W14T3/Group-Project/commit/b467640ca62803add4f946b3495fa4ef94c2a463

#####NOT DONE:  
loadLoc(): moves view elements to the model  
removeFromCache(): moves modifying model to inside model  
loadCache(): moves loading model to inside model  
loadFav(): moves loading model to inside model  
inCache(): moves checking model to inside model  
inFav(): moves checking model to inside model  
saveProfileImg(), saveProfile(): moves saving model to inside model  
addToFav(), removeFromFav(): moves favorite model to comment model  
loadComment(): moves loading model to inside model  
loadCommentReplies(): moves loading replies to inside model.  

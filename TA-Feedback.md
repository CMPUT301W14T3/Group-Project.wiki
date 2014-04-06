### week 6 (Feb 13)
* you don't have much in your git repo/wiki/issue tracker yet - make sure to commit early and often
* there are points for git use, so again - COMMIT YOUR STUFF having one big commit at the end is not good form
* the sooner you push your things to github/your team repo, the sooner everyone can collaborate/build off your work
* if you wanted, you could just put all the user stori * click handlers etc. are pretty heavy in terms of code.
    * try creating the controllers in onCreate instead of making new ones in each handler
    * elastich search calls should happen in controller or model, not in view
	* click handlers should, essentially, just grab the related data from inputs etc. and get a controller to do everything
es on one page, but if you want to do separate pages that's okay


### March 2

#### code base / UML
 * code looks nice so far, although it is very bare!
 * UML is looking much better, but there are a few questions:
 * Interfaces are good, but something actually needs to implement them
 * An interface with all private attributes is not super useful
 * The purposes of many classes/interfaces are unclear.
   * Eg. why would I want an instance of the CreateComment interface?
 * make sure your code matches your UML
 * Be careful w/ aggregation vs. composition. Why does Commenter compose SortController?

#### code documentation
 * don't forget your javadoc. Writing it all at once after finishing the code is usually a big pain. Having good comments makes it easier to work together.

#### test cases
 * WHERE ARE YOUR TESTS? You aren't required to do TDD (although I would like it!), but having no tests at all is not acceptable

### March 8
 * still most of the activity on your project is by kchow3
 * javadoc is looking good
 * instead of having TODOs in code, you should use the issue tracker
 * not really much useful code in master - mostly auto-generated stuff it looks like.
 * not much for me to review (hopefully you have lots of work done in your individual forks!!!). In general, my previous feedback stands


### March 15

Reminder: these reviews are not in-depth like the marking will be. You are still responsible for making sure you meet all of project part 3 requirements.

### Code Base

 * You still have a bunch of unused interfaces that don't have to exist
 * click handlers etc. are pretty heavy in terms of code.
    * try creating the controllers in onCreate instead of making new ones in each handler
    * elastich search calls should happen in controller or model, not in view
	* click handlers should, essentially, just grab the related data from inputs etc. and get a controller to do everything

### OOD
 * UML diagram is still very big and hard to read

### code documentation
  * in general, your javadoc seems to be pretty good.

### reuse statement
 * make sure all instances of code reuse are documented, in tests or wherever! Even if you just looked at a stack overflow question, it should be linked in a comment.

### test cases
 * these do not seem super complete.
 * the tests you do have don't seem very useful

## March 30

 * don't comment code, delete it. Git will save the old stuff for you if you ever need it again (you probably won't)
 * code is looking pretty good
 * some code in activities (eg. MainActivity that shouldn't be there (like making unique id, changing preferences, etc.)
 * at least one design pattern! :)
 * need more tests!!
 * still have commenter and user models? I think these could be consolidated (maybe just add save/load methods to commenter)
 * looks like your documentation for the new user story is done :)
 * looks like issues are being used well
 * don't forget your refactorings!

### Practice Presentation Feedback
 * get a bigger/faster AVD that will fill almost the whole screen
 * more practice!
 * try to avoid crashes ;)
 * keep it professional
 * one person talk, one person run the app
 * have your data ready to show off the sorting stuff
 * set up geolocation stuff with DDMS before presenting

### April 5
 * this refactoring commit: [https://github.com/CMPUT301W14T3/Group-Project/commit/9311ed848bda195e0f91ee78f3b6b1bfe7f23be0](https://github.com/CMPUT301W14T3/Group-Project/commit/9311ed848bda195e0f91ee78f3b6b1bfe7f23be0) was a step in the right direction, but I really don't like using strings that way (for the sorting style) an Enum would be better.
 * don't forget to run JDeodorant as part of your refactoring stuff (it mentions this on the assignment) you don't need to run all the refactorings, but you should document why you do or don't. I ran JDeodorant and at least some of the proposed changes look reasonable
 * new user story documentation looks good
 * current sequence diagram is bad, but we talked about it in the lab.
 * looks like you haven't started the release planning?
 * issue tracker usage seems to have gotten worse
 * still missing a bunch of tests
 * lots of the tests you have don't make any sense (eg. commentPageActivityTest.testOnCreate())
 * some tests don't even have asserts?



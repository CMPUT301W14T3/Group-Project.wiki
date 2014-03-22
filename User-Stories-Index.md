# User Stories:

0.Example User Story
* [[0.1. Use Case: Creating a Use Case]]

1.As a user, I want to sort comments by proximity to me.
* [[1.1. Use Case: Sort by Proximity]]

2.As a user, I want to sort comments by proximity to another location.
* [[2.1. Use Case: Sort Comments by Choosen Location]]

3.As a user, I want to make new top level comments (comments with no parents).
* [[3.1. Use Case: Create Top Level Comments]]
  * This references Use Case [[7.1. Use Case: Attaching a Picture]]

4.As a user, I want to browse top level comments.
* [[4.1. Use Case: Browse Top Level Comments from Beginning]]
* [[4.2. Use Case: Browse Top Level Comments from Other Views]]

5.As a user, I want to browse comment replies.
* [[5.1. Use Case: Browse Top Level Comment Replies]]
  * This references Use Case [[4.1. Use Case: Browse Top Level Comments from Beginning]] and [[4.2. Use Case: Browse Top Level Comments from Other Views]] 
* [[5.2. Use Case: Browse Replies to a Reply]]
  * This references Use Case [[5.1. Use Case: Browse Top Level Comment Replies]]

6.As a user, I want to reply to comments.
* [[6.1. Use Case: Reply to comments]]
  * This references Use Case [[7.1. Use Case: Attaching a Picture]]

7.As a user, I want to attach a picture to my comment.
* [[7.1. Use Case: Attaching a Picture]]
  * This references Use Case [[3.1. Use Case: Create Top Level Comments]] and [[6.1. Use Case: Reply to comments]]

8.As a user, I want to sort comments by pictures.
* [[8.1. Use Case: Sort Comments by Pictures]]

9.As a user, I want to sort comments by date or some scoring system (data proximity).
* [[9.1. Use Case: Sort Comments by Date]]
* [[9.2. Use Case: Sort Comments by Other Location]]

10.As a user, I want comments that I read or comments that I've indicated I want to read, to be locally cached so I can read them when I am not on the internet.
* [[10.1. Use Case: Save Read or Marked Comments]]
* [[10.2. Use Case: Read Saved Comments When Offline]]

11.As a user, I want to explicitly save some comments as favorites.
* [[11.1. Use Case: Set Favorite's Folder]]
  * This references Use Case [[12.1. Accessing Favorites With or Without Internet]]
* [[11.2. Use Case: Save Comment as Favorite]]

12.As a user, My favorites and their replies should always be available to me regardless of network connectivity.
* [[12.1. Accessing Favorites With or Without Internet]]

13.As a comment author, I want to edit my comment (because I don't have the grammars).
* [[13.1. Edit Comment]]

14.As a comment author, if I have internet, I want my comments pushed and shared with all other users of the app immediately.
* [[14.1. Push and Share Comments]]

15.As a user, I want to see the latest greatest comments immediately.
* [[15.1. Use Case: Latest and Greatest Comments]]

16.As a user, be default, I should see the most fresh comments.
* [[16.1. See Most Recent Comments]]

17.As a comment author, my geo location should be the default location of the comment I am authoring.

Since this is just default location refer to [[3.1. Use Case: Create Top Level Comments]] or [[6.1. Use Case: Reply to comments]]

18.As a comment author, I want to change the geo location of my comment.
* [[18.1. Change Geo Location of Comment]]

19.As a user, if my phone connects to the internet while this app is open it should load all the latest and greatest and most relevant comments.
* [[19.1. Use Case: Updating Content at Program Start]]
* [[19.2. Use Case: Update Content]]

20.As a comment author, I set my username.
* [[20.1. Set Username]]

21.As a comment reader I see the commentor's username.
* [[21.1. Use Case: See Commentor's Username]]

22.As a author, I want to attach a profile to my username. This profile should have a profile picture and a biography and social media contact information.
* [[22.1. Use Case: Attach Profile to Username]]
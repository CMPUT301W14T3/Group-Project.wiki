Use Case Name: Read Saved Comments When Offline

Participating Actors: User

Goal: Read the saved comments when there is no internet connection.

Trigger: User selects the page that contains the saved comments view.

Precondition: The user knows that they want to view the saved comments.

Postcondition: On success, system loads the saved comments view for the user and lists all the comments that they have saved. Also if the cache is too big start removing the older saved comments to make room for the new comments.

Basic Flow:

1. User chooses to view the saved comments view.
2. System updates the view(removing old comments if needed) and lists the comments that the user has saved.
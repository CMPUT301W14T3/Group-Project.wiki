1. Fork repo [[https://github.com/CMPUT301W14T3/Group-Project]]

2. Clone your fork of the original team repo where User is your username:  
git clone https://github.com/<User>/Group-Project.git

3. Setup the remote named "upstream" to pull from original team repo, when you want the changes uploaded to original team repo:  
git remote add upstream https://github.com/CMPUT301W14T3/Group-Project.git

4. Check that you have the remote added name upstream:  
git remote -v

Now that the remote is setup you can get changes from the original team repo to your local repo by:  
git pull upstream master

You can also add, commit, pull and push to your fork repo on github:  
git add .  
git commit -a  
git pull origin master  
git push origin master  

You can also push to the original team repo:  
git push upstream master

Or you can create a pull request in your fork and merge it using github to the original team repo.

Pushing and Pulling go like this:  
git pull [remote name you want to get changes from, example: upstream] [branch name you want to put the pulled changes in, example: master]  

git push [remote name you want the changes to go to, example: upstream] [branch name of the branch that you want to push changes to, example: master]
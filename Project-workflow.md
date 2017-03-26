After cloning the project (git clone https://github.com/weclaw1/aws_tsp.git)

1. Pull latest changes from upstream to master  
git checkout master  
git pull
2. Create and switch to the new branch  
git checkout -b <name_of_new_branch>
3. Make your changes and commit them with  
git add -A  
git commit -m "Description of your changes"
4. Push your branch on github  
git push origin <name_of_new_branch>
5. Make a pull request from pull requests tab on github, base branch should be master, compare branch should be your new branch. Input title and description of your changes, remember to put somewhere the number of the issue which will be fixed by the pull request.

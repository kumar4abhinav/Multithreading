Commands to run

Pre-requisitie (One time activity from CLI)

1) 	git --version
	//Check if GIT is installed in the machine

2) 	git config --global user.email "63488089+kumar4abhinav@users.noreply.github.com"
	//Configure email id globally for all repositories on git machine

3) 	git config --global user.name "Kumar Abhinav"
	//Configure username globally for all repositories on git machine
	

//	Project initialization for remote git
	
	
1) git config --global user.name
	//Verify username configured in git
	
2) git config --global user.email
	//Verify email configured in git

3) 	git init
	// Run this from the root directory of project to initialize empty Git repository

4) 	git add .
	// Stage all new, modified, and deleted files in the current directory and its subdirectories. This command is the first step in saving changes to the Git project.

5)	git commit -m "Initial commit of Java project"

6) 	git remote add origin https://github.com/kumar4abhinav/Multithreading.git
	//Specify remote repository, remote repo named as origin

7) git push -u origin master
	Track changes to remote master so that it can do push and pull

8) 	git add -A
	//Stage all changes (new, modified, and deleted files)

9)	git commit -m "commit 2"
	//create a new commit with a message "commit 2"

10)	git push -u origin master
	//Push changes to origin at master branch
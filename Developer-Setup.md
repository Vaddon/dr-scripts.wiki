# Setting up your lich developer environment using the terminal

1. Install lich
 
 Follow the instruction from https://lichproject.org/download.html

2. Fork this repository
   
 Forking creates a separate environment for you to change. You will need to make a pull request to have these changes deployed.

3. Clone the repository to your local machine

 Cloning creates a local copy of a remote repository. Run `git clone git@github.com:rpherbig/dr-scripts.git` in whatever directory you like.

4. Add this repository as a remote repository

 You will fetch updates from this repository and merge them to your fork

4. Symlink your cloned repository to your lich scripts folder

5. Run DR and toggle the development environment

 ```
 >;e toggle_developer_mode
 --- Lich: exec1 active.
 [exec1: Developer mode now set to: true]
 --- Lich: exec1 has exited.
 ```
 This will disable script updates and you will have to update using `git fetch upstream` and `git merge upstream/master`

6. Create a branch

7. Create a pull request
This page describes a procedure for setting up a team's code repository on a Linux machine using git and GitHub.

# Cloning `ftc-app`
This allows us to easily update ftc-app whenever FIRST pushes an update.
 1. `cd` into the directory you want to keep ftc-app in
 2. `git clone https://github.com/ftctechnh/ftc_app.git`

# Clone team repository
First, add the public key of the local computer to GitHub. Then:
 1. In ftc-app, edit .gitignore and add the following line:  
    `TeamCode/`    
    This tells the ftc-app repository to ignore team code, which is what we want. We are going to clone the team's repository from GitHub into `TeamCode/`, and want to avoid "nesting" git repositories.
 2. `cd ftc-app/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/`
 3. `git clone $ADDRESS_OF_REPOSITORY` (should be something like `git@github.com:username/repo.git`)
 4. In Android Studio, open Settings, click on Version Control, and change the VCS root to `TeamCode/src/main/java/org/firstinspires/ftc/teamcode/`.
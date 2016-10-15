This page describes a procedure for setting up a team's code repository on a Linux machine using git and GitHub.

# Clone `ftc-app`
This allows us to easily update ftc-app whenever FIRST pushes an update.
 1. `cd` into the directory you want to keep ftc-app in
 2. `git clone https://github.com/ftctechnh/ftc_app.git`

# Create and add SSH key to GitHub
*NOTE*: This step is only done once per machine.
 1. Generate a per-machine SSH key, with no passphrase and the computer's name as the comment:  
    `ssh-keygen -t rsa -b 4096 -C "$COMPUTER_NAME"`
 2. Open `~/.ssh/id_rsa.pub` with a text editor and copy its contents to the clipboard.
 3. In GitHub settings, go to the [keys page][1], click on "New SSH Key", and paste the key from step 2.
 4. Provide git with an identity for commits. We will abuse the email field so it contains the computer name instead.  
    `git config --global user.name "Trinity Robotics"`  
    `git config --global user.email "$COMPUTER_NAME@robotics.tsdch"`

# Clone team repository
 1. In ftc-app, edit .gitignore and add the following line:  
    `TeamCode/src/main/java/`    
    This tells the ftc-app repository to ignore team code, which is what we want. We are going to clone the team's repository from GitHub into `TeamCode/`, and want to avoid "nesting" git repositories.
 2. `cd ftc-app/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/`
 3. `git clone $ADDRESS_OF_REPOSITORY .` (should be something like `git@github.com:username/repo.git`)
 4. In Android Studio, open Settings, click on Version Control, and change the VCS root to `TeamCode/src/main/java/org/firstinspires/ftc/teamcode/`.

[1]: https://github.com/settings/keys
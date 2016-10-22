This page describes a procedure for setting up a team's code repository on a Linux machine using git and GitHub.

# Create and add SSH key to GitHub
*NOTE*: This step is only done once per machine.
  1. Generate a per-machine SSH key, with no passphrase and the computer's name as the comment:  
    `ssh-keygen -t rsa -b 4096 -C "$COMPUTER_NAME"` (where $COMPUTER_NAME looks like `ShyGuy (Len-017)`)
  2. Open `~/.ssh/id_rsa.pub` with a text editor and copy its contents to the clipboard.
  3. In GitHub settings, go to the [keys page][1], click on "New SSH Key", and paste the key from step 2.
  4. Provide git with an identity for commits. We abuse the email field so it identifies the computer used to make the commit.  
    `git config --global user.name "Trinity Robotics"`  
    `git config --global user.email "$COMPUTER_NAME@robotics.tsdch"` (where $COMPUTER_NAME looks like `shyguy`)

# Clone `ftc_app`
This allows us to easily update our copy of ftc_app whenever FIRST pushes an update.
  1. `cd` into the directory you want to keep ftc_app in
  2. `git clone https://github.com/ftctechnh/ftc_app.git`
    - Optionally, you can add `ftc_yyyy` to the end of the command if you want to keep multiple teams' code on the same machine. If you do this, change all mentions of `ftc_app` to `ftc_yyyy`

# Clone team repository
  1. In `ftc_app`, edit .gitignore and add the following line:  
    `TeamCode/src/main/java/`    
    This tells the ftc_app repository to ignore team code, which is what we want. We are going to clone the team's repository from GitHub into `TeamCode/src/main/java/org/firstinspires/teamcode`, and want to avoid "nesting" git repositories. Commit this change with `git commit -m 'gitignore team code' -a`.
  2. `cd ftc_app/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/`
  3. `rm readme.md`
  4. `git clone $ADDRESS_OF_REPOSITORY .` (should be something like `git@github.com:username/repo.git`)
  5. In Android Studio, open Settings, click on Version Control, and change the VCS root to `TeamCode/src/main/java/org/firstinspires/ftc/teamcode/`.

[1]: https://github.com/settings/keys
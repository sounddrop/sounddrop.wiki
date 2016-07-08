#### Logging onto the server
We use digital ocean for hosting. First step, give Duana/Tam your ssh keys, then in your terminal:
* `ssh root@sounddrop.audio`

#### Adding new keys
* `ssh root@sounddrop.audio`
* `cd .ssh`
* `vim authorized_keys`
* copy the public key to the bottom of the file (step by step instructions below b/c vim is weird)
  * G => to go to the bottom of the file
  * o => to enter insert mode in a new line
  * paste the key
  * ESC => to leave insert mode
  * :wq => to save and exit vim
  * ENTER => pat yourself on the back for a job well done

#### Deploying
* `./deploy.sh` from your local machine (not from the server)

#### Entering the rails console on the server
* `cd /home/rails`
* `bundle exec rails c`


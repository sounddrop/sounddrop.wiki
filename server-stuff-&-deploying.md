#### Logging onto the server
We use digital ocean for hosting. First step, give Duana/Tam your ssh keys, then in your terminal:
* ssh root@sounddrop.audio

#### Adding new keys
* ssh root@sounddrop.audio
* cd .ssh
* vim authorized_keys
* copy the public key to the bottom of the file (step by step instructions below b/c vim is weird)
  * GG => to go to the bottom of the file
  * $ => to go to the end of the line
  * i => to enter interactive mode in vim so that you can actually do stuff
  * enter => to go to a new line
  * paste the key
  * :wq => to save and exit vim
  * pat yourself on the back for a job well done

#### Deploying
* if you didn't change the database at all: `./deploy.sh` from your local machine (not from the server)

#### Entering the rails console on the server
* `cd /home/rails`
* `bundle exec rails c`


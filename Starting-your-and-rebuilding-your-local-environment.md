_If you are on Windows, remember that you probably need to run 'Git Bash' as Administrator_

## Starting your box

1. Go to where you have your `ludumdare/www` folder
2. (Optional) `git pull upstream master` to get the newest version of the code
3. `vagrant up` to start your box.
4. `vagrant ssh` to login to your box.

If it is your first time, you probably want to setup your database tables: `sudo ./db_create.sh`

## Making the page

Inside your box

1. `cd www`
2. You might need to do `npm install` but it should not be neccesary
3. `make` to build newest version.

## Testing things out:

**Testing in debug mode:**
http://ludumdare.org/?debug

**Manage events:**
http://192.168.48.48/dev_events.php [More info here](Adding-a-new-Event)

**Simulate event:**
`~/www/sandbox/simulate_ld_event 50 actions` [More info here](Adding-a-new-Event)
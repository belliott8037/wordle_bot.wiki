Cronning this bot was a learning experience.

Lessons learned:
1) cron jobs need full pathing (ie. /home/pi/path_to_the_script.sh not ./script.sh)
2) Set the execution permissions for your scripts being ran and files being written to on the pi, everything isn't defaulted to what you think it is.
3) Set the bot token variable that you use in the script to login to the .bash_profile file in the home directory and then run a "source .bash_profile to read it in.
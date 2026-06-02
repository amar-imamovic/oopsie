# Hack The Box - Starting Point - Oopsie


## With what kind of tool can intercept web traffic?

- Answer: proxy

## What is the path to the directory on the webserver that returns a login page?

Possible username: admin@megacorp.com

- Answer: /cdn-cgi/login

## What can be modified in Firefox to get access to the upload page?

We will take the longshot and just give hydra a shot while we investigate further

Command: hydra -I -l admin -P /usr/share/wordlists/rockyou.txt 10.129.95.191 http-post-form "/:username=^USER^&password=^PASS^:S=302"

- Answer: /cdn-cgi/login

- User: robert
- Password: M3g4C0rpUs3r!

## What can be modified in Firefox to get access to the upload page?

- Answer: cookie

Visit Account page of the panel after login as guest and change the cookie.

- Role: admin

- User: 34322


## What is the access ID of the admin user?

- Answer: 34322

## On uploading a file, what directory does that file appear in on the server?

Based of out gobuster enumeration the folder is /uploads

- Answer: /uploads

## What is the file that contains the password that is shared with the robert user?

- Command: nc -lvnp 4444

So edit and upload the php-reverse-shell.php file to the server and visit /uploads/php-reverse-shell.php

We get a shell and you can upgrade it with python3 so you can delete clear the screen.

- Answer: db.php

- User: robert

- Password: M3g4C0rpUs3r!

Now we can SSH into the machiene and continue our enumeration.

## What executible is run with the option "-group bugtracker" to identify all files owned by the bugtracker group?

- Answer: find

## Regardless of which user starts running the bugtracker executable, what's user privileges will use to run?

- Answer: root

## What SUID stands for?

- Answer: Set owner User ID

## What is the name of the executable being called in an insecure manner?

- Answer: cat

## Submit the flag located in the robert user's home directory.

- Answer: f2c74ee8db7983851ab2a96a44eb7981

## Root Flag

- Command: bugtracker

- Command: ../root.txt

- Answer: af13b0bee69f8a877c3faf667f7beacf

Hey, bro. You can check out the bot as much as you want, go through it in detail—there’s nothing malicious in the code.
If you’re just getting started, here’s a quick summary of what you need to do:

Step 1: Fill in the required fields in config.json and index.js.
Step 2: Open CMD from the top bar of the folder and run this command:
go build mfa.go
This will build the MFA into an .exe file so you can start it easily. It works just like a start.bat.
Step 3: First run mfa.exe, then run start.bat. If you see the “MFA received” log, it means it’s working fine.
Note that start.bat doesn’t output logs to the CMD screen, so don’t worry if you think the bot isn’t running—it actually is.



Note: This code also has a feature to catch dropped boosts, so you can use it with confidence.


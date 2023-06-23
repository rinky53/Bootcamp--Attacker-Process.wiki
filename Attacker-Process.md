# Web Server

After getting en ARIN assigned IP addresses for whitehatfun.com's domain I ran an NMAP scan on the list and found that there was a server listening on port 80. I opened up a browser and began enumerating it. Quickly I noticed a "Upload" directory and thought it would be super useful if I could upload some form of script to build a reverse shell back to my machine or better yet, even just load an executable:

![[Pasted image 20230612133515.png]]
12:35^
![Pasted image 20230612133515](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/0c672a8d-cf3b-4363-b34c-ff85af7c8e83)


I Would normally do some further enumeration here, but knowing the setup....since I built it, it would be futile as I would not discover any additional machines as the webserver is locked down to incoming connections only per my firewall. 

Now that I have an executable planted and have noted the directory it was saved to (http://172.168.160.106/DVWA/hackable/uplods/whoami.exe) I can browse to that location to execute my file. My executable is built for windows machines however so this will not work. I also want to move the file out of the main upload directory in the hopes that it stays hidden. To do this, I upload another php script that builds a reverse shell to my machine and navigate to the directory it was saved in,click the file and voila:
![Pasted image 20230612134603](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/f9a88092-33db-4bd7-bbd7-78e90388da2e)

I could attempt to exploit this machine, but again, knowing the lab and understanding that the domain controller is my target I will look for additional targets and try to exploit a machine with domain admin privileges.

# Phishing campaign

I decide to create a phishing campaign that I will send out to a list of usernames I found on the web, as well as some I found on the whitehatfun website. I create a compelling word document that leaves absolutely no doubt my document needs to be downloaded and opened. Upon being opened the document has a macro in it that goes out and grabs the "whoami.exe" file from the webserver in the previous step, saves it in the \Users\Public directory and executes it. All I need to do is sit and wait with a listener ready to take on incoming connections and hope someone falls for my email verbiage:

![Pasted image 20230612135800](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/b3ba2303-9763-4875-80c6-d509e39668e5)

The first thing I need to do is establish some form of persistence. If the user didn't already know this file was bogus, they will now and I may not get another window of opportunity to establish a foothold. While I have a shell opened, I need to see what privileges the connected account has...maybe I got lucky and can make domain changes on my first try!
![[Pasted image 20230612140349.png]]
![Pasted image 20230612140349](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/113cbd0a-53ee-45f5-a63d-0c1a2943042b)
No such luck. This is a standard user, however they are associated with the BUILTIN\Administrators group which may aid us in application usage, tool installation and UAC avoidance. We also note that the Domain controller is named "WHITEHATFUN-DC" which we will save for later. We also notice that they are a part of a GPO called BadGuysGPO that we may be able to exploit later for nefarious purposes....wonder what that guy did that's so bad? Maybe it's because of poor security hygiene so let's see if there are any useful documents:
![Pasted image 20230612163937](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/1cbd21eb-aa62-4c55-a28d-c0c09c31f208)

Would you look at that? Some people never learn! Now that we potentially have his domain password and know that we are associated with the BUILTIN admins group I should be able to run some commands If I can click on them to "Run as Administrator". 

There are several ways to skin this cat, but if RDP is running on this machine, that would give me the best opportunity to play around and save time. Unfortunately however, because this user is clearly behind a firewall (Meterpreter shows the incoming IP as the outside firewall interface), unless someone foolishly enabled destination nat rules for RDP from the internet to their LAN, I likely won't be able to connect. To fix this, I will build a remote ssh tunnel from the windows machine to my kali box and set up port forwarding to send port 13389 to the windows machine on port 3389 over the SSH tunnel.

Putty is installed on may windows machines, but in order to access it I would need the GUI of desktop which i don't have yet. Instead, I could download the cli tool for putty called "plink" and run my tunnel command through it. Let's see if that works:
![Pasted image 20230612155303](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/b61d9680-4009-4cf0-af9c-0d4c670ad2c2)


Success! Now I will attempt to build the tunnel and see if we can connect via RDP using Vader's login information from the file he saved on his computer:

![Pasted image 20230612155153](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/11d6558b-0646-45c3-9269-46e53d6dd8e1)


For persistence, I have an executable that will check in to google sheets every so often to see if there is a new command for it to run. I can type [most] commands in it that can be run in the command prompt, allowing me to regain control of the computer if our "whoami.exe" executable is deleted or if the user reboots prior to me making the whoami.exe a scheduled task. Using a different method also hedges my bets and at least gives me a fair shot at a stable back door. With RDP Open we will download my C2 executable from my Kali web server, save it locally in the users home directory so that user can execute it at boot and create a scheduled task to execute the application any time the user logs on:

![Pasted image 20230612161805](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/472f91b3-255f-465f-83b2-01394f77007a)

After a reboot, I can go to my google sheet and see that the computer has checked in. I run some commands to confirm the backdoor is up and operational:

![Pasted image 20230612162004](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/54a15bcf-7b9f-4b98-8082-411a7fbdba1f)


Feeling confident that I will now have consistent access to Vader's machine I think it is time to start expanding and see if we can land another machine that has elevated privileges. Let's find out where our DC is. A basic System-info command will give us the name of our DC and an nslookup should resolve that hostname to an IP we can target:

![Pasted image 20230612165404](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/e4d40696-e9de-4cf2-8cb0-6b705986c0c7)

Looks like the DC name is WHITEHATFUN-DC and resides at address 192.168.16.13...a network probably associated with important corporate assets. Let's run a scan to see what ports are open on this box. After downloading and installing nmap ( which an attacker wouldn't normally do because of the noise it makes) we can see that our DC does not seem to be running any services other than those intended for a domain controller:

![Pasted image 20230613145138](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/22e344bc-2596-4e1d-837e-bf6b91fcdf88)

While it is possible for a domain controller to be directly exploitable through specific vulnerabilities, we'll see if there may be another box in that segment that we can exploit. Let's scan that network to see what is likely on it then repeat our scan:

![Pasted image 20230613155836](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/0ba147f3-d504-4b23-ab0e-dcdd4cddd3bd)

As you can see above, a ping sweep returned two addresses beyond the DC; the gateway firewall IP (won't be messing with that!) and another IP. After a can we see that port 8080 is open so we use our rdp session to see what we can find out:

![Pasted image 20230613160137](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/bc401512-94ad-41f5-835e-1abbc8caac72)

Looks like a jenkins web server for CI/CD pipelines and automation tasks. After taking a look at the source code and running a directory buster on the server, nothing stands out as problematic, however we have a hunch that because the web server is supposed to be isolated in a segmented network that guard could have been down and the default credentials may still be in place. After a quick google search we plug in the username :admin" and password of "admin".:

![Pasted image 20230613160550](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/9f392fac-84ef-4619-98fb-c25e3b8c5418)

Surprise surprise...lessons will be learned after this! Further research on the jenkins web server suggests that we might be able to use the tool to run commands locally...that is after all the substance of a solid automation framework. In order to run a command, we need to create an "Item" and associate a "build step" with it that is of type "Execute Windows Batch Command" that has a batch command we would like the system to run along with the patch. Let's find out who are user is by running the whoami executable via a batch command:
![[Pasted image 20230613162003.png]]
![Pasted image 20230613162003](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/b2ac53ec-bf74-4b07-afb8-f018b6a7592f)

It looks like the server admin account is a domain joined account. Time to see the permissions:

![Pasted image 20230613162046](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/96fd1ece-6299-44da-bc21-0cb95eca1930)

As fortune would have it, our user is associated with the Domain Admins group. Since we can run batch commands and have domain admin group privileges, we should pretty easily be able to create a reverse shell by fetching our executable from the first step, and running it:

![Pasted image 20230613165240](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/0d615808-3cd8-446a-9583-fdb0a5f78783)

After downloading the file, we edit the build to execute the file giving it the path mentioned in the above screenshot. We'll set up a meterpreter handler for the incoming connection and execute the whoami.exe file using Jenkins:

![Pasted image 20230613164009](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/fa3f0c9e-a15b-4472-ad73-836f2877ca52)

Now we can free ourselves from that risky RDP session and manage jenkins through the reverse shell. We can also make changes to the GPOs as domain admin and can create an account for use later should we need it. Most importantly, we can drop some ransomeware on the DC to encrypt everything and force the whitehatfun team to either pay us or rebuild everything knowing that their data might be released to the dark web.

![Pasted image 20230613173536](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/57173889-491c-4e16-9d49-ff6ce59f3614)

We can use powershell to copy files from this computer to another I and do just that to get "whoami.exe" onto the domain controller. We set up a listener and then use Invoke-Command to execute the file we just sent to the DC to attempt to gain a reverse shell:

![Pasted image 20230613175837](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/60d79c0a-94f3-4ce4-aab5-5d8f73448585)

Now that we are in we can change passwords, add accounts or do whatever else we please. Below, I'll change the Administrator password just for fun and I'll download a crypto-locker for extortion purposes:

![Pasted image 20230613180252](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/4122b661-69db-44aa-8239-47ec89d24f96)

For the final send off:

![Pasted image 20230613181659](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/af14eb53-ae9d-40ba-ac54-f8fdd3bfda20)

Now I execute the file via the remote shell connection to my Kali box and watch my lab go up in flames:

![Pasted image 20230613182257](https://github.com/rinky53/Bootcamp--Attacker-Process/assets/26468606/713c1582-a91c-42c0-ba58-d5bcdaf1b13b)

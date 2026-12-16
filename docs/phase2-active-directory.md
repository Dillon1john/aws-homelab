# Phase 2: Active Directory and DNS on Windows Server

[Back to main README](../README.md)


## Goal
Add a Windows Server domain controller to the private subnet to practice Active Directory, DNS, and common service desk tasks, reaching it securely through the existing bastion host

## Design Decisions
- **Self-managed AD on EC2** instead of AWS Managed Microsoft AD, to keep costs low and to learn how AD is installed and configured.
- **Private subnet, no public IP** the domain controller is only reachable through the bastion.
- **DHCP not configured** AWS provides DHCP for the VPC, so running my own DHCP server isn't practical here.

## Build Steps

### 1. Launch the Windows server
<img width="440" height="629" alt="Screenshot 2026-11-09 at 11 11 28 PM" src="https://github.com/user-attachments/assets/7743cf3f-72e1-4963-8196-3098cce90a5d" />

- **Name:** 'dc01'
- **AMI:** Windows Server 2022 Base 
- **Instance type:** t3.medium
- **Subnet:** private, no public IP
- **Security group:** 'dc-sg'

| Resource | Type | Port | Source |
| ------ | ----- | ----- | ------ |
| dc01 | RDP | 3389 | Bastion security group |
<img width="1440" height="851" alt="Screenshot 2026-11-09 at 10 58 40 PM" src="https://github.com/user-attachments/assets/332d9929-6d5f-4f24-9783-b637f17aed9b" />

### 2. Retrieve the Administrator password
Decrypted the Windows Administrator password in the EC2 console using my key pair. The password is stored privately and is not included in this repo. 
<img width="1413" height="773" alt="Screenshot 2026-11-09 at 11 44 19 PM" src="https://github.com/user-attachments/assets/1d4c758b-38ed-4c1d-a10b-d09a643c3795" />

### 3. Connect with RDP through the bastion
RDP can't reach the private subnet directly , so I tunneled it through SSH: <br>
`ssh -i ~/Downloads/bastionKey.pem -L 3389:DC_PRIVATE_IP:3389 ec2-user@BASTION_PUBLIC_IP` 
- **-L 3389:DC_PRIVATE_IP:3389:** forwards my local port 3389 through the bastion to the domain controller's RDP port
- Then connect a Remote Desktop client to 'loclhost:3389'
  
   <img width="1413" height="349" alt="Screenshot 2026-11-09 at 11 58 30 PM" src="https://github.com/user-attachments/assets/b1a3160a-8dcf-45c8-8639-654dfb464260" />


### 4. Install and Configure Windows RDP client 

In order to reach the Windows VM, I start off by downloading the Windows Remote Desktop application from the app store
<img width="912" height="690" alt="Screenshot 2026-11-10 at 12 00 41 AM" src="https://github.com/user-attachments/assets/ba4c628b-30ce-4dd0-83c2-535a1de61bcd" />

After installing, I select the option to add new PC and then input the username and password I received in step 2. I save the PC name as 'localhost' 
<img width="1282" height="832" alt="Screenshot 2026-11-10 at 12 04 10 AM" src="https://github.com/user-attachments/assets/9708dc24-c74e-4aaf-9c3f-d6a1276c1555" />

<img width="1282" height="832" alt="Screenshot 2026-11-10 at 12 04 20 AM" src="https://github.com/user-attachments/assets/552c0a27-6e8f-4ca3-af5c-a4fca97a4679" />

<img width="1440" height="900" alt="Screenshot 2026-11-10 at 12 05 51 AM" src="https://github.com/user-attachments/assets/c1921b2f-7d11-499c-bb92-ed98884f19de" />
I have now successfully connected to the Windows VM through the RDP client


### 5. Install Active Directory and DNS

**Install the Active Directory role** 

<img width="779" height="32" alt="Screenshot 2026-11-10 at 12 11 13 AM" src="https://github.com/user-attachments/assets/afc3c9b8-ad93-496e-9811-d0295247c842" />

- `Install-WindowsFeature`: adds a role to Windows Server
- `AD-Domain-Services`: the Active Directory Domain Services role
- `-IncludeManagementTools`: installs the admin tools (Active Directory Users and Computers, PowerShell AD commands)

**Create the domain and promote the server to a domain controller**

 <img width="949" height="54" alt="Screenshot 2026-11-10 at 12 16 10 AM" src="https://github.com/user-attachments/assets/6686aa2f-bfe4-41b5-8bad-fbe5379acaf5" />

 -`Install-ADDSForest`: creates a new forest and domain and makes this server its domain controller
 - `-DomainName`: the domain's DNS name (`homelab.local`)
 - `-DomainNetbiosName`: the short login name (`HOMELAB`)
 - `InstallDns`: installs DNS, which AD needs to locate domain controllers

I created a DSRM (recovery) password when prompted and sorted it privately. The server rebooted automatically, and I logged back in as `HOMELAB\Administrator`


**Verification:** `Get-ADDomain` confirmed the domain `homelab.local`.
 <img width="960" height="540" alt="Screenshot 2026-11-28 at 12 27 50 PM" src="https://github.com/user-attachments/assets/692a11e2-aea4-4fb6-85d9-ec28fe8d914d" />


### 6. Build the directory

Created an OU (Organizational Unit), a security group, and a user, then placed the user in the group.

**Create an Organizational Unit**
<img width="800" height="36" alt="Screenshot 2026-11-10 at 1 22 57 AM" src="https://github.com/user-attachments/assets/9d79bcbe-37bb-481c-963a-65f7d03b96f7" />


- `New-ADOrganizationalUnit`: Creates an Organizational Unit, a folder inside the AD that holds users groups and computers.
- `-Name "Lab Users"`: The Organizational Unit's name.
- `-Path "DC=homelab, DC=local"`: Location to create Organizational Unit, top level of the domain.

**Create Security Group**
<img width="955" height="31" alt="Screenshot 2026-11-10 at 1 35 45 AM" src="https://github.com/user-attachments/assets/286edf04-9ec9-4060-91bd-79cba7975a31" />

- `New-ADGroup`: Creates Security Group
- `-Name "Helpdesk"`: Sets the group name.
- `-GroupScope Global`: Sets the Group Scope as global. This holds users in it's own domain and grants permission to access outside domains.
- `-Path "OU=Lab Users,DC=homelab,DC=local"`: Places the group inside the Lab Users Organizational Unit.

**Store Passwords Securely**

<img width="614" height="23" alt="Screenshot 2026-11-10 at 1 41 54 AM" src="https://github.com/user-attachments/assets/9b499a94-031e-425e-b196-303e4014ab10" />

- `$pw`: A variable that holds the password for the next command.
- `Read-Host`: Prompts to type a value
- `-AsSecureString`: Hides the characters typed as stores them encrypted in memory in order to prevent public viewing or access.

**Create the User**
<img width="1266" height="40" alt="Screenshot 2026-11-10 at 1 47 19 AM" src="https://github.com/user-attachments/assets/7a07048b-55eb-4367-86f4-bdb8fb233f49" />
- `New-ADUser`:Creates a user account
- `-Name"Test User"`: The display name shown in AD
- `-SamAccountName "tuser"`: The login name (the user in as HOMELAB\tuser).
- `-AccountPassword $pw`: Sets the password from the variable above.
- `Enabled $true`: Turns the account on. (Accounts are disabled by default)
- `-Path "OU=Lab Users,DC=homelab,DC=local"`: Puts the user in the Lab Users OU.

**Add User to the Group**

<img width="825" height="25" alt="Screenshot 2026-11-10 at 1 48 56 AM" src="https://github.com/user-attachments/assets/96c55776-b4dc-4df2-83df-69fb442ac0fa" />

- `Add-ADGroupMember`: Adds one or more members to a group.
- `-Identity "Helpdesk`: The group to add them to.
- `Members "tuser"`: The user, identified by their login name.


### 7. Service Desk Practice Tasks

- [X] Reset a password and unlock an account
- [X] Disable and re-enable an account
- [X] Move a user between Organizational Units
- [X] Add and remove a user from a group

✅**Reseting Password and Unlocking User Account**

First, I navigate to Administrative Tools through the Control Panel and locate "Active Directory Users and Computers".
<img width="960" height="540" alt="Screenshot 2026-11-10 at 1 50 02 AM" src="https://github.com/user-attachments/assets/2b20967b-16ac-4574-960b-3441e8ac8b07" />

After locating the Active Directory in Administrative Tools, I navigate into homelab.local (the active directory) and then open the "Lab Users" folder.

<img width="960" height="540" alt="Screenshot 2026-11-10 at 1 50 27 AM" src="https://github.com/user-attachments/assets/39926b8c-26c7-4b51-8890-283b4ed66e63" />

I then right click on "Test User" which is the user I made previously. This displays multiple option including "Reset Password" which is what I need to click on in order to being the password reset process.
<img width="960" height="540" alt="Screenshot 2026-11-10 at 1 50 45 AM" src="https://github.com/user-attachments/assets/fae25c7c-2717-41c9-adf0-61c776984ee1" />

After clicking on "Reset Password" a prompt appears that allows me to input new password and confirm new password. In addition to this, there are two selectable options with the first being an option to make the user with changed password have to input a new password when logging in after the initial change. This option makes the password I put for the user a temporary password. The second option is to lock or unlock the users account through the domain controller

<img width="960" height="540" alt="Screenshot 2026-11-10 at 1 51 38 AM" src="https://github.com/user-attachments/assets/2babaa77-aecf-4063-a557-7fea820ad932" />

The password is then changed with a prompt confirming.
<img width="960" height="540" alt="Screenshot 2026-11-10 at 1 53 09 AM" src="https://github.com/user-attachments/assets/6482e607-b290-4ec4-9388-1ffefc5d8476" />

-------------------------------------------------------------------------------------------------
✅**Disabling and Re-enabling the User**

For this next service desk task I remain in the same User section as I was in previously for changing the password. I then right click the Test User and there is an option for "Disable Account".

<img width="960" height="540" alt="Screenshot 2026-11-10 at 1 54 11 AM" src="https://github.com/user-attachments/assets/cb65263e-d0a1-4d02-a7da-29e293005a3d" />

After clicking "Disable Account", a prompt appears confirming that the account is disabled.

<img width="960" height="540" alt="Screenshot 2026-11-10 at 1 53 51 AM" src="https://github.com/user-attachments/assets/c4854f79-b2df-42be-bb94-83373c308013" />

The process for re-enabling the user is very similar to the process for disabling. In order to complete this process, I right click on the User to have the options appear.


<img width="960" height="540" alt="Screenshot 2026-11-10 at 1 53 59 AM" src="https://github.com/user-attachments/assets/fe0e1d82-e1c1-4bb9-a12c-57485e509531" />

After clicking on "Enable Account", A prompt appears confirming that the account has been enabled. 

<img width="960" height="540" alt="Screenshot 2026-11-10 at 1 53 59 AM" src="https://github.com/user-attachments/assets/30a73689-83a3-4973-b629-ada596b8405d" />


✅**Moving a User Between Organizational Units**

The first step is to open Active Directory Users and Computers located in Windows Administrative tools. After opening, I right-click on homelab.local and hover over "New" to select the option "Organizational Unit" performing this action creates a new group that i can assign users to. 
<img width="1920" height="1080" alt="Screenshot 2026-12-15 at 7 29 30 PM" src="https://github.com/user-attachments/assets/87b8391b-6a3d-4c04-bebe-b2a7c1b75408" />

After selecting the option to make the new organizational Unit, a pop up appears prompting me to name the OU and select if i want to protect it from accidental deletion.
<img width="1920" height="1080" alt="Screenshot 2026-12-15 at 7 29 51 PM" src="https://github.com/user-attachments/assets/4bd95477-af1a-429e-8d47-94e54c6c1007" />

The new OU is then shown within homelab.local.
<img width="1920" height="1080" alt="Screenshot 2026-12-15 at 7 30 03 PM" src="https://github.com/user-attachments/assets/9c9802a6-cfdd-4cc2-b1ad-25f58889533f" />

I then navigate to the Lab Users OU where I stored my test user. I right-click on the user and select the option "Move"
<img width="1920" height="1080" alt="Screenshot 2026-12-15 at 7 30 37 PM" src="https://github.com/user-attachments/assets/a52ff4d6-3d47-42c6-835c-30911b5f787b" />

A pop up then appears showing the different containers that I can move the User to. I highlight the OU I recently created, IT Staff, and then select ok.
<img width="1920" height="1080" alt="Screenshot 2026-12-15 at 7 30 47 PM" src="https://github.com/user-attachments/assets/a1015f9d-cc8d-4bd2-9303-7f70b50c0e64" />

The user is now located in IT Staff OU 
<img width="1920" height="1080" alt="Screenshot 2026-12-15 at 7 30 58 PM" src="https://github.com/user-attachments/assets/178f5af3-90f4-4e01-a780-7ef1427fa50e" />

-------------------------------------------------------------------------------------------------

✅**Removing and Adding User From a Group**
I navigate to my test user currently located in IT Staff OU and double click on it to have the user's properties menu appear. 
<img width="1920" height="1080" alt="Screenshot 2026-12-15 at 7 32 28 PM" src="https://github.com/user-attachments/assets/f4d36c29-66df-49b0-927b-0ee5eacbac98" />

I then click on the "Member of" tab where i can find which groups this user is associated with. 

<img width="1920" height="1080" alt="Screenshot 2026-12-15 at 7 32 50 PM" src="https://github.com/user-attachments/assets/f90ceb0b-93f3-41fb-8bac-07f6f65ccfd2" />

I highlight the group "Helpdesk" and then select the remove button located below the group listing.
<img width="1920" height="1080" alt="Screenshot 2026-12-15 at 7 33 17 PM" src="https://github.com/user-attachments/assets/ef958193-0642-4316-8b53-34e7787e3144" />

 A prompt then appears confirming the removal of user from group. I select "yes".
 <img width="1920" height="1080" alt="Screenshot 2026-12-15 at 7 33 26 PM" src="https://github.com/user-attachments/assets/0a8fcc84-dfc2-40c3-8047-e319508598e8" />

Helpdesk is no longer listed. I click on "Apply" to have the changes set.
 <img width="1920" height="1080" alt="Screenshot 2026-12-15 at 7 33 33 PM" src="https://github.com/user-attachments/assets/12a069ad-d7b1-405a-a397-61cab83e9949" />


 In order to Add the user back to the Helpdesk group, I select the "add" button located under the "member of" listing. A window box then appears with the title "Select Groups". There are three options: select object type, group location, and name of group. I then manually type in the target group "Helpdesk" in the box for name of group which is an existing group. 
 <img width="1920" height="1080" alt="Screenshot 2026-12-15 at 7 34 13 PM" src="https://github.com/user-attachments/assets/d9895ecd-a4ee-4a73-aea4-4f0a8570aeb6" />

 I then press enter and click on "Apply" to set the changes.
 
 <img width="1920" height="1080" alt="Screenshot 2026-12-15 at 7 34 29 PM" src="https://github.com/user-attachments/assets/ceb0f88d-ab57-427e-b7bd-a9eda17e3a2c" />



-------------------------------------------------------------------------------------------------




## Troubleshooting Log

| Problem | Cause | Fix |
| ------ | ------ | ---- |
| Could not connect to Windows VM after pausing and restarting EC2 servers | Public IP for bastion server changes every restart| Changed the public IP in shell command to match newly changed IP|

-------------------------------------------------------------------------------------------------

## Lessons Learned

- **Key pairs have to match the instance.** A `.pem` file only works for instances launched with that exact key pair, and AWS can't swap the key on a running instance. I now check "Key pair assigned at launch" first when I get "Permission denied (publickey)."
- **`-i` doesn't carry over to the jump host.** With `ssh -J`, the `-i` option only applies to the final server. The bastion hop used an old key from my SSH agent, and running `ssh-add` on the correct key fixed it.
- **Test each hop separately.** Connecting to the bastion on its own before trying the full jump command is now my first debugging step.
- **RDP can be tunneled through SSH.** My domain controller has no public IP, so I used `-L 3389:DC_PRIVATE_IP:3389` through the bastion instead of opening RDP to the internet.
- **Stopping instances changes more than the bill.** I'm not charged instance hours while stopped, only for the disks, but the bastion's public IP changes on every restart and I have to update my commands. Private IPs stay the same.
- **Windows costs more, so I manage it carefully.** I stop `dc01` after every session and check billing weekly, so my $10 budget alert is a backup and not my main safeguard.
- **Active Directory and DNS depend on each other.** AD uses DNS to find domain controllers, so `Install-ADDSForest -InstallDns` sets them up together.
- **DHCP works differently in AWS.** AWS handles DHCP for the whole VPC, so instead of running my own server I'd use a DHCP option set to point instances at my domain controller for DNS.
- **Structure makes the directory manageable.** OUs keep accounts organized and groups let me manage access by role, which made moving users and changing group membership straightforward.
- **Read errors closely.** A stray character on the end of an IP gave me a "could not resolve hostname" error, and checking the command carefully saved time.
  

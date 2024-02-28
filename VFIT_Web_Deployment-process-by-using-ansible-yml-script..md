# Pre-requirements from Build server to Web deployment servers.
1. The RTC-Build server must be installed with `Ansible` 
2. Generate the `public` key and `private` key RTC-Build server and Web deployment servers.

## `Process for Key Generation in RTC-Build server and place in Web-deployment servers`
* First Generate the `Public` and `Private` keys in ``RTC-Build`` and `Web-Deployment` servers as well.

`Command for key generate
**$ssh-keygen**
Press enter up to the key to generate`

Keys should be stored in `**/home/user/.ssh**`


* Place the `RTC-Build` server public key in all the `Web-Deployment` servers in `/home/user/.ssh/``authorized` keys

###Steps to run the ansible_deployment yml script
1. Untar the file in the build server and place the required `.ear` file and `.txt` file in the Build server source path.
2. `web_deployment_final_deskspace2.yml` This script will take the backup of existing .ear and .txt files in one of the servers and place the new .ear and .txt files to the required deployment server.




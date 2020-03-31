Welcome to the Framework wiki!

Here you'll learn how to setup your own server, in both windows and linux environments.

Before starting, you should have both life_server and Altis_Life.Altis packaged as a pbo.
You can find it already packaged in our releases tab, or you can pack it using pboManager.

Download extDB3 from Torndeco's Bitbucket repository. Note: extDB3 is required for Altis Life RPG v5.0.0 as of commit 8de51bd.

If you're using a version <=4.4R4, extDB2 can be found here. It comes with both (Windows & Linux) versions. Just replace any mention of extDB3 in this guide with extDB2 and make sure to use the old extDB2-conf.ini format since it differs from extDB3.

Windows Server
Requirements:

MySQL Server / MariaDB Server (MariaDB is recommended)
Steam CMD
vc2015 redist (x86)
vc2015 redist 64-bit (Only needed if you're running the 64-bit Arma server executable)
Step 1: (Installing MySQL server)

Download MariaDB server, install it and take note of your root login and password.
Next, open HeidiSQL (Or MySQL WorkBench, or navicat... Heidi is already installed with MariaDB) and start a new session.
Once the session has been started, open AltisLife.sql and edit the string 'changeme' to a password of your choice.
CREATE USER IF NOT EXISTS `arma3`@`localhost` IDENTIFIED BY 'changeme';
Once the password has been changed, go to File > Load SQL File. Then, select the AltisLife.sql file. It'll open a new tab, then, just select the play button.
Now, refresh it and you'll see a new database in the left, with the name "AltisLife".
Note: If you use MySQL, server version 5.6.5 or higher is required.

Step 2: (Installing Arma 3 Server)
This step is only needed if you don't have the ArmA 3 client already installed, if so, you can use its directory.

Extract steamcmd to the folder where you want your ArmA 3 server to be installed.
Now, double click on it, and it'll start to set the environment.
When it finishes, you'll see a white line starting with "Steam>" in the cmd.
Now do this:
Steam> login 'steamlogin' 'steampassword' 'steamguardcode'
Steam> app_update 233780 validate
Steam> quit
obs: steamguardcode is optional, and only for accounts with mobile guard enabled.
Example:

Steam> login armalife 123456 qtk4c
Steam> app_update 233780 validate
Steam> quit
Step 3: (Installing needed Mods/Mission)

After installing your ArmA 3 server, in the folder where you put steamcmd.exe, go: steamapps > common > Arma 3 Server
Afterwards, create a new folder with the name: @life_server, and inside this folder, another one with called: Addons
Now, go back to the ArmA 3 Server folder and create one more folder with named: @extDB3
It should be like this:
Arma 3 Server
├ @life_server
| └ Addons
└ @extDB3
After this, copy the life_server.pbo to @life_server > Addons folder and the Altis_Life.Altis.pbo to MPMissions folder.
--------------------------------------------------

If you are using 5.0.0+, please note the following:

5.0.0 and future builds have two different SQMs (for both Altis & Tanoa). If you are downloading from the GitHub itself, these are contained within an SQMs folder, and you must do the following:

Open SQMs folder
Copy SQM for your chosen map
Move SQM into Altis_Life.Altis (or Tanoa_Life.Tanoa etc)
Rename SQM to mission.sqm
--------------------------------------------------

And then, open extDB3-vXX.7z and extract @extDB3 and tbbmalloc.dll, in the Windows folder, to your ArmA 3 Server folder.
It should be like this:
Arma 3 Server
├ @life_server
| └ Addons
|   └ life_server.pbo
├ @extDB3
| ├ extdb-conf.ini
| └ extDB3.dll
├ MPMissions
| └ Altis_Life.Altis.pbo
└ tbbmalloc.dll
Step 4: (Configuring extDB3)

Open the extdb3-conf.ini file (inside the @extDB3 folder)
Inside it, edit it to resemble this:
[altislife]
IP = MyDatabaseIP
Port = 3306
Username = MyDatabaseLogin
Password =  MyDatabasePassword
Database = altislife
Example:

[altislife]
IP = 127.0.0.1
Port = 3306
Username = arma3
Password =  123456
Database = altislife
Obs: Use 127.0.0.1 as IP if the MySQL server shares the same machine with arma3server.

Step 5: (Starting server)

First, we need to create a batch file. For this, open the notepad, and paste this:
@echo off
echo ==============================
echo Starting the Altis Life Server
echo ==============================
echo.

set svExe=arma3server_x64.exe
set svPort=2302
set svMod=@life_server;@extDB3;

IF not exist "basic.cfg" (
  echo ==============================
  echo    Creating basic.cfg file
  echo ==============================
  echo.

  echo MaxMsgSend = 128; >> basic.cfg
  echo MaxSizeGuaranteed = 512; >> basic.cfg
  echo MaxSizeNonguaranteed = 256; >> basic.cfg
  echo MinBandwidth = 131072; >> basic.cfg
  echo MaxBandwidth = 2097152000; >> basic.cfg
  echo MinErrorToSend = 0.001; >> basic.cfg
  echo MinErrorToSendNear = 0.01; >> basic.cfg
  echo MaxCustomFileSize = 1310720; >> basic.cfg
  echo class sockets{maxPacketSize = 1400;}; >> basic.cfg
  echo adapter=-1; >> basic.cfg
  echo 3D_Performance=1; >> basic.cfg
  echo Resolution_W=0; >> basic.cfg
  echo Resolution_H=0; >> basic.cfg
  echo Resolution_Bpp=32; >> basic.cfg
  echo terrainGrid=25; >> basic.cfg
  echo viewDistance=2000; >> basic.cfg
  echo Windowed=0; >> basic.cfg

  PING -n 2 127.0.0.1>nul
)

IF not exist "config.cfg" (
  echo ==============================
  echo    Creating config.cfg file
  echo ==============================
  echo.


  echo hostName = "ArmaLife Server -- Altis"; >> config.cfg
  echo password = ""; >> config.cfg
  echo passwordAdmin = "123456"; >> config.cfg
  echo serverCommandPassword = ""; >> config.cfg
  echo logFile = ""; >> config.cfg
  echo motd[] = { >> config.cfg
  echo }; >> config.cfg
  echo. >> config.cfg
  echo motdInterval = 3; >> config.cfg
  echo maxPlayers = 75; >> config.cfg
  echo kickduplicate = 1; >> config.cfg
  echo verifySignatures = 2; >> config.cfg
  echo allowedFilePatching = 0; >> config.cfg
  echo requiredSecureId = 0; >> config.cfg
  echo voteMissionPlayers = 3; >> config.cfg
  echo voteThreshold = 1.5; >> config.cfg
  echo disableVoN = 0; >> config.cfg
  echo vonCodecQuality = 10; >> config.cfg
  echo persistent = 1; >> config.cfg
  echo timeStampFormat = "none"; >> config.cfg
  echo BattlEye = 1; >> config.cfg
  echo. >> config.cfg
  echo doubleIdDetected = ""; >> config.cfg
  echo onUserConnected = ""; >> config.cfg
  echo onUserDisconnected = ""; >> config.cfg
  echo onHackedData = ""; >> config.cfg
  echo onDifferentData = ""; >> config.cfg
  echo onUnsignedData = ""; >> config.cfg
  echo regularCheck = ""; >> config.cfg
  echo. >> config.cfg
  echo class Missions >> config.cfg
  echo { >> config.cfg
  echo  class Mission_1 >> config.cfg
  echo  { >> config.cfg
  echo      template = "Altis_Life.Altis"; >> config.cfg
  echo      difficulty = "regular"; >> config.cfg
  echo  }; >> config.cfg
  echo }; >> config.cfg

  PING -n 2 127.0.0.1>nul
)

:folder
set Folder=ServerProfiles
IF not exist %Folder% (
  echo ==============================
  echo Creating ServerProfiles Folder
  echo ==============================
  echo.

  mkdir %Folder%

  PING -n 2 127.0.0.1>nul
)

echo ==============================
echo Server .exe: %svExe%
echo ==============================
echo.


start "" "%svExe%" -cfg=basic.cfg -config=config.cfg -profiles=ServerProfiles -nosound -port=%svPort% -serverMod=%svMod% -autoInit;
PING -n 2 127.0.0.1>nul

echo ==============================
echo Listening to port: %svPort%
echo ==============================
echo.

PING -n 2 127.0.0.1>nul

echo ==============================
echo Mods: %svMod%
echo ==============================
echo.

PING -n 8 127.0.0.1>nul
@exit
Then, save it as startserver.bat and place it inside your ArmA 3 server folder
Now, just double click it and the server will start with all the needed mods & config files
Obs: Remember to install the vc2015 redist (x86) before starting the server. Otherwise, you won't be able to connect to the database.
Obs2: The batch creates both config & basic CFGs in the root folder. Obs3: The RPT logs from the server are saved in the ServerProfiles, inside your ArmA 3 server folder.

#### Linux Server
This specific tutorial was written for Debian Jessie. Some command may vary depending on your Linux Distribution. The two most popular and recommended Distros are Debian and Ubuntu. This guide presumes you are using a remote connection, if not, simply execute the instructions locally.

Note: make sure all files are case sensitive and without any caps as followed.

<b>Requirements:</b>
* MySQL Server
* _(Optional)_ [PuTTY](http://www.putty.org/) for remote connections
* _(Optional)_[FileZilla](https://filezilla-project.org/) for remote connections
* _(Optional)_[HeidiSQL](http://www.heidisql.com/) for remote connections
* Root Access or Sudo privileges


<b>Step 1: (Setup Steam User)</b>
* Connect to your server and switch to `root` or a user with `sudo` priveleges. 
* Run `apt-get update && apt-get upgrade` 
* Run `useradd -m -s /bin/bash steam` to add a user named "steam" and give it a password by running `passwd steam`
* Give steam `sudo` privileges by running `usermod -aG sudo steam`
* Switch to steam by running `su steam`
* Create new Directory for steamCMD by running `mkdir ~/steamcmd && cd ~/steamcmd`

<b>Step 2: (Setup SteamCMD)</b>
_Note: This part varies per operating system, please visit [this link](https://developer.valvesoftware.com/wiki/SteamCMD#Linux) if you are running something other then Debian or Ubuntu)_

* First we must install our prerequisites. Run this: `sudo dpkg --add-architecture i386`
* Then `sudo apt-get update && sudo apt-get upgrade`
* Now run: `sudo apt-get install lib32gcc1 lib32stdc++6 libc6 libtbb2:i386 `
* Inside the steam directory that we made before, run `wget "https://steamcdn-a.akamaihd.net/client/installer/steamcmd_linux.tar.gz"` to download steamCMD.
* Extract it by running `tar zxvf steamcmd_linux.tar.gz`
* Now execute steamcmd by running `./steamcmd.sh` The first time you run it, it will download all the remaining dependencies. 
* You should now be in steamCMD and see `Steam>`. 

<b>Step 3: Install Arma 3</b>
* At this point, you need to create a **new** steam account purely for use of the server. **This account does NOT need to have Arma 3 purchased on it**
* At the `Steam>` prompt, type in `login <youraccountusername>` Proceed to sign in.
* Now, install Arma 3 and validate it by running `app_update 233780 validate` Wait for the `Success! App '233780' fully installed.` message.
* Now type `exit` to exit the steam shell.
* Create the directories to store the Arma 3 profile files by running `mkdir -p ~/".local/share/Arma 3" && mkdir -p ~/".local/share/Arma 3 - Other Profiles"`
* Run `ln -s //mpmissions //MPMissions` to solve possible errors.

<b>Step 4: (Setting up mySQL)</b>
_Note: This step presumes you already have mySQL installed, if not please visit the following link related to your Distro: [DEBIAN](https://www.linode.com/docs/databases/mysql/how-to-install-mysql-on-debian-8) / [UBUNTU](https://www.linode.com/docs/databases/mysql/install-mysql-on-ubuntu-14-04) / [OTHER](https://www.if-not-true-then-false.com/2010/install-mysql-on-fedora-centos-red-hat-rhel/) _

* Using your SSH Client, login to mySQL by typing `mysql -u <username> -p` and enter your password.
* Now run: `CREATE USER 'arma3'@'%' IDENTIFIED  BY '<password>';`
* Followed by `GRANT ALL ON altislife.* to 'arma3'`
* Open a text editor and paste the contents of [AltisLife.sql](https://github.com/AsYetUntitled/Framework/blob/master/altislife.sql) into it. Edit the following lines:
```
CREATE DEFINER=`arma3`@`localhost` PROCEDURE `resetLifeVehicles`()
BEGIN
  UPDATE `vehicles` SET `active`= 0;
END$$

CREATE DEFINER=`arma3`@`localhost` PROCEDURE `deleteDeadVehicles`()
BEGIN
  DELETE FROM `vehicles` WHERE `alive` = 0;
END$$

CREATE DEFINER=`arma3`@`localhost` PROCEDURE `deleteOldHouses`()
BEGIN
  DELETE FROM `houses` WHERE `owned` = 0;
END$$

CREATE DEFINER=`arma3`@`localhost` PROCEDURE `deleteOldGangs`()
BEGIN
  DELETE FROM `gangs` WHERE `active` = 0;
END$$

CREATE DEFINER=`arma3`@`localhost` PROCEDURE `deleteOldContainers`()
BEGIN
  DELETE FROM `containers` WHERE `owned` = 0;
END$$

CREATE DEFINER=`arma3`@`localhost` PROCEDURE `deleteOldWanted`()
BEGIN
  DELETE FROM `wanted` WHERE `active` = 0;
END$$
```
<b>TO:</b>

```
CREATE DEFINER=`arma3`@`%` PROCEDURE `resetLifeVehicles`()
BEGIN
  UPDATE `vehicles` SET `active`= 0;
END$$

CREATE DEFINER=`arma3`@`%` PROCEDURE `deleteDeadVehicles`()
BEGIN
  DELETE FROM `vehicles` WHERE `alive` = 0;
END$$

CREATE DEFINER=`arma3`@`%` PROCEDURE `deleteOldHouses`()
BEGIN
  DELETE FROM `houses` WHERE `owned` = 0;
END$$

CREATE DEFINER=`arma3`@`%` PROCEDURE `deleteOldGangs`()
BEGIN
  DELETE FROM `gangs` WHERE `active` = 0;
END$$

CREATE DEFINER=`arma3`@`%` PROCEDURE `deleteOldContainers`()
BEGIN
  DELETE FROM `containers` WHERE `owned` = 0;
END$$

CREATE DEFINER=`arma3`@`%` PROCEDURE `deleteOldWanted`()
BEGIN
  DELETE FROM `wanted` WHERE `active` = 0;
END$$
```

* Save this file as 'AltisLife.sql'. Now open HeidiSQL connect to your SQL Server.
* Press File > Load SQL File. Select AltisLife.sql and press the play button.
* Refresh HeidiSQL and you should see the AltisLife database on the left.

<b>Step 4: (Installing Mods/Mission)</b>
_Note: This step presumes you already have FTP installed and enabled, if you do then click on your Distro for help. [DEBIAN](https://wiki.debian.org/vsftpd) / [UBUNTU](http://www.krizna.com/ubuntu/setup-ftp-server-on-ubuntu-14-04-vsftpd/) / [OTHER](https://www.linux.com/blog/install-and-configure-ftp-server-redhatcentos-linux)_
* Now, we will want to move to an FTP connection along side our SSH to make things a bit easier. You can use whatever client you want but I prefer [FileZilla](https://filezilla-project.org/)
* Once connected to your server locate go to your Arma 3 server files. It is usually under either `/home/steam/Steam/steamapps/common/Arma 3 Server` or `/home/steam/steamcmd/arma3`
* In that directory, create a new folder named **@life_server**, and inside this folder create another folder called: **Addons**
* Now, go back to the ArmA 3 Server Folder and create one more folder named **@extDB3**
* It should look like this:
```
Arma 3 Server
├ @life_server
| └ Addons
└ @extDB3
```
* After this copy the <b>life_server.pbo</b> to <b> @life_server > addons folder</b> and the <b>Altis_Life.Altis.pbo</b> to the <b>MPMissions</b> folder.
* It should look like this:
```
Arma 3 Server
├ @life_server
| └ addons
|   └ life_server.pbo
├ @extDB3
| ├ addons
| ├ logs
| ├ sql_custom
| ├ extdb-conf.ini
| ├ extDB3.dll
| └ extDB.so

├ MPMissions
| └ Altis_Life.Altis.pbo
```
* Using your FTP client, recursively set the permissions of the folders above to `775`, or alternatively run `sudo chmod -R 775 "@extDB3" "@life_server" "mpmissions"` in your SSH console.
* Now run `cd @extDB3` and either rename the <b>extDB3.pbo > extdb3.pbo</b> located under 'Addons' or run this command: `find . -depth -exec rename 's/(.*)\/([^\/]*)/$1\/\L$2/' {} \;`

<b>Step 5: (Configuring extDB3)</b>
* Open the <b>extdb3-confi.ini</b> file (inside the <b>@extDB3 folder</b>)
* Inside it, edit this:
```
[altislife]
IP = 127.0.0.1
Port = 3306
Username = changeme
Password =  changeme
Database = changeme
```
to this:
```
[altislife]
IP = MyDatabaseIP
Port = 3306
Username = MyDatabaseLogin
Password =  MyDatabasePassword
Database = altislife
```
Obs: Use 127.0.0.1 as IP if the MySQL server shares the same machine with arma3server.

<b>Step 6: (Config Files)</b>
* At this point, we need to create our **server.cfg** file. Simply open up a text editor and visit [this link](http://pastebin.com/jsGTxr8w) for an example **server.cfg** or vist [here](https://community.bistudio.com/wiki/server.cfg) for full documentation. Save the file as **server.cfg** then upload it to your servers root directory. (It should be by `arma3server`, `steamclient.so` and a bunch of other files)
* Next is the **basic.cfg** file. Simply do the same as above. [This link](http://pastebin.com/EdvW2Rf0) should contain everything you need, but you can [click here](https://community.bistudio.com/wiki/basic.cfg) for the full documentation. Upload this file in the same directory as `server.cfg`
* With both files uploaded, you need to set their permissions up. With FileZilla, you can right click both **server.cfg** and **basic.cfg**, select 'File Permissions', and where it says "Numeric Value" enter `775`. Alternatively, you can run `sudo chmod 775 "server.cfg" "basic.cfg"` on your SSH client.

<b>Step 7: (Starting Server)</b>
* Create a new file named <b>launch.sh</b> and enter: 
```
#!/bin/bash

./arma3server -config=server.cfg -cfg=basic.cfg -nosound -serverMod="@life_server;@extDB3;" -profiles=<servername> -autoinit -port <ENTER PORT>

```
You can edit/expand this by [reading this doc](https://community.bistudio.com/wiki/Arma_3_Startup_Parameters)

* Change the permission by running `sudo chmod 775 launch.sh` and make it executable by running `sudo chmod +x launch.sh`
* You can now run your server by executing `./launch.sh`

Obs: When downloading extDB3, make sure you download the version with "+linux" by the name.
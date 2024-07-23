### Update History/Changelogs

### Update 2.0.0

I have created Installer 2.0.0 that will merge into 1 .sh file, making it an actual ToolBox.

2.0.0 has commands you can execute at the beginning.

Commands Currently In:

1. `Full` - The Full command will Do the entire installer Pterodactyl + Wemx w/ Databases Creations.
1. `Wemx` - This only installs/Jumps to the Wemx Installer w/ Database Creations, which skips Pterodactyl Installer if you dont need Pterodactyl.
1. `UpdateWemx` - This will run the Wemx Update, sometimes manually updating is hard, this simplifies things.
1. `RenewCert` - This will run the Certbot Renew, which is only supports HTTPs method. DNS requires a human pasting the code into Cloudflare or etc.
1. `UserCreate` - This will execute the php artisan for user creation to add more Admin Users or "Regular" Users. You can Select Wemx OR Ptero when asked.
1. `MakeMyDBPublic` - This will modify the bind address from `127.0.0.1` to `0.0.0.0` (You can change this manually in `/etc/mysql/mariadb.conf.d/50-server.cnf`) This is mostly for ClientDBs for Pterodactyl that allow your users to use PhpMyAdmin.

Planned/Future Commands:

1. `WemxSSO` - This will install the SSO into Pterodactyl, This will Modify the Wemx .env File to paste the code.
1. `CleanUpPterodactyl` - This will copy the Resource Folder to `old.resources`, then run the Ptero installer to get clean files for Pterodactyl (Useful for Uninstalling Addons)
1. `DatabaseBackup` - This will make a copy of all your Databases.
1. `DirectoryBackup` - This will copy Wemx & Pterodactyl Directories with Docker Containers for wings.


### Update 2.1.1

[!] UPDATED MariaDB from 10 -> 11.1 (As tested and stable enough) | Please make sure you backup your DB or at least have one before running if in PROD.

2.1.1 has added better menus, more clarity and works intended on FRESH versions of Ubuntu 22.04.6 LTS
- Removed Very OLD Legacy of "Importing Users from WemX Billing Module" if ran, it will sudo make a user like choosing option 2.
+ New Menus, No Need to type stuff out anymore, just use the numbers to select the menu or selections you need.
+ Auto Update Feature. It will ask you if you want to update to the latest live via github.
+ Sudo Checking or Root Checking. SH will check if the user has used `sudo bash xyz`, this will end the script unless its ran by root without sudo.
+ One Time Boot Loader. This will download and install ALL libraries/repos for Pterodactyl/Wemx/MariaDB/PHP 8.1 (8.3 Next Update for Wemx) etc...

### Update 2.2.0

+ TinyMC Updater, This adds the ability to replace the TinyMC API Key as when you run the Updater for Wemx, it gets overwritten and the Admin TinyMC key does NOT work as its hard coded.


Please Leave Bug Reports on This (Currently the Toolbox is in beta as it very messy to deal with at the moment, code wise)
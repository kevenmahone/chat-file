working chat file provided by the programer

install mybb forum and php dependency for nginx.

if during the install of the chat when loading the chat.php page .. example .onionsite/chat/chat.php 
if we have a white page Verify the var/log/nginx/error.log file .. if is say because of the helper module
is probably because is missing this to be installed:

sudo apt-get install php-intl



this is a part of php install :
sudo apt install -y php8.2 php8.2-cli php8.2-fpm php8.2-gd php8.2-mbstring php8.2-xml php8.2-mysql php8.2-pgsql

actually in 2025 nov is php 8.2 who is installed.

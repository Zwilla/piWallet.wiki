## Setup Instructions

Setup:
*  coin daemons, 
* mySQL
* phpmyadmin on the server
* Clone piWallet git clone https://github.com/Zwilla/piWallet.git
* Move files to your web directory mv piWallet/ /var/www/
* Upload the sql file to your sql server under a new database titled "wallet" (using mysql client or phpmyadmin)
* Edit "common.php" (Enter Coin Information, Database Information & Donation Information)

The wallet should now be running. Login with the default username of piWallet and the password of changeme
* CHANGE THE PASSWORD RIGHT AWAY and 
* enable Google 2Factor Authentication

The wallet should now be running and ready to send/receive
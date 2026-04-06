Phase 1 — Install & start server
1
Download & install XAMPP
Go to apachefriends.org → download the Windows installer → run it → install to default path C:\xampp
Recommended version: PHP 8.x with MySQL 8.x
2
Start Apache & MySQL
Open XAMPP Control Panel → click Start next to Apache → click Start next to MySQL. Both should turn green.
If port 80 is blocked: click Config → Apache → change Listen 80 to Listen 8080. Then access via http://localhost:8080
Phase 2 — Set up the database
3
Open phpMyAdmin
In your browser, go to:
http://localhost/phpmyadmin
4
Run the SQL schema
In phpMyAdmin → click the SQL tab (top menu) → open database.sql from the ZIP → paste all contents → click Go.
This creates the database crud_app, tables users & records, and a demo account.
Phase 3 — Place the app files
5
Copy webapp folder to htdocs
Extract the ZIP → copy the entire webapp/ folder into:
C:\xampp\htdocs\webapp\
Your final structure should look like:
C:\xampp\htdocs\webapp\
  ├── index.html
  ├── database.sql
  ├── config\
  │   └── db.php
  └── api\
      ├── auth.php
      └── records.php
6
Edit database credentials
Open config/db.php in Notepad or VS Code and set:
define('DB_HOST', 'localhost');
define('DB_USER', 'root');   // XAMPP default
define('DB_PASS', '');       // XAMPP default = empty
define('DB_NAME', 'crud_app');
XAMPP's default MySQL user is root with no password — the above config works out of the box.
Phase 4 — Run the app
7
Open the app in your browser
http://localhost/webapp/
You should see the DataVault login screen.
8
Login with demo account
Use the pre-seeded account to test immediately:
Username : demo
Password : password
Or click Register to create your own account.
Common errors & fixes
ERR
Blank page / 500 error
Wrong DB credentials in config/db.php. Double-check username & password. Check XAMPP's error log: C:\xampp\apache\logs\error.log
ERR
"Table doesn't exist"
You forgot to run database.sql. Go to phpMyAdmin → SQL → paste and run it again.
ERR
Port 80 conflict (Skype / IIS)
In XAMPP → Apache → Config → change Listen 80 to Listen 8080. Restart Apache. Access via http://localhost:8080/webapp/
ERR
Login says "Unknown action"
The API path is wrong. Make sure your folder is directly inside htdocs/ as htdocs/webapp/ — not nested deeper like htdocs/projects/webapp/.

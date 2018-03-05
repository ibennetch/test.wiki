- cd application_root_dir (directory under which subdirectory `src` resides)
- mkdir tmp;
- mkdir logs;
- set permissions for tmp and logs directory
  - ```HTTPDUSER=`ps aux | grep -E '[a]pache|[h]ttpd|[_]www|[w]ww-data|[n]ginx' | grep -v root | head -1 | cut -d\  -f1````
  -     HTTPDUSER=`ps aux | grep -E '[a]pache|[h]ttpd|[_]www|[w]ww-data|[n]ginx' | grep -v root | head -1 | cut -d\  -f1`
  - `setfacl -R -m u:${HTTPDUSER}:rwx tmp`
  - `setfacl -R -d -m u:${HTTPDUSER}:rwx tmp`
  - `setfacl -R -m u:${HTTPDUSER}:rwx logs`
  - `setfacl -R -d -m u:${HTTPDUSER}:rwx logs`
``
- Rename the example files `config/app_example.php` to
  `config/app.php` and fill out the required info.
  Make sure to change the salts, debug level and
  the database credentials in the `app.php` file.
- Rename the `oauth_example.php` to `oauth.php` and follow the instructions below
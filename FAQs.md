**How do I center my map?**  
Edit Index.php  
center: new google.maps.LatLng(34.034453,-118.341293)  

**Warning: simplexml_load_file() [function.simplexml-load-file]: http:// wrapper is disabled in the server configuration by allow_url_fopen=0 in/nfs/c03/h06/mnt/49788/domains/thedboard.com/html/geocode.php on line38**  
You need to enable fopen on your server  
http://stackoverflow.com/questions/3694240/add-allow-url-fopen-to-my-php-ini-using-htaccess  
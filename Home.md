# nginx

`
server {
	listen 8881;
	listen [::]:8881;

	server_name shopify.aiku.io;



	root "/home/inikoo/shopify/current/public";
	index index.html index.php;

        charset utf-8;

	location / {
		try_files $uri $uri/ /index.php?$query_string;
	}

        error_page 404 /index.php;

	location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
        }

        location ~ /\.(?!well-known).* {
         deny all;
        }
}
`
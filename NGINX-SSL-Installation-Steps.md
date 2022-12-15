## Copy SSL Certificate Files
Firstly, you’ll need to copy all the certificate files and save them in an appropriate directory within the NGINX server. And, for better security, keep it in readable format through the root.

You’ll require to concatenate two certificates into a single file using the below-mentioned command:
`cat your_domain_exmaple_name.crt Intermediate.crt >> bundle.crt`

 Edit virtual host file of NGINX server. And, for editing, all you have to do is copy the existing server module into the secure one and paste it into the original:
`server {

listen   443;

ssl    on;

ssl_certificate    /etc/ssl/your_domain_name.pem; (or bundle.crt)

ssl_certificate_key    /etc/ssl/your_domain_name.key;

server_name your.domain.com;

access_log /var/log/nginx/nginx.vhost.access.log;

error_log /var/log/nginx/nginx.vhost.error.log;

location / {

root   /home/www/public_html/your.domain.com/public/;

index  index.html;

} }`

And once you submit the code mentioned above, you’ll require to restart the server using the NGINX server:
`sudo /etc/init.d/nginx restart`

Source: https://cheapsslweb.com/resources/how-to-install-ssl-certificate-in-nginx-server
    <VirtualHost *:80>
      RewriteEngine on
      ReWriteCond %{SERVER_PORT} !^443$
      #RewriteRule ^/(.*) https://%{HTTP_HOST}/ [NC,R,L]

      # Admin email, Server Name (domain name), and any aliases
      ServerAdmin servers@sokikom.com
      ServerName sokikom.com
      ServerAlias sokikom.com

      # Index file and Document Root (where the public files are located)
      DirectoryIndex index.html index.php
      DocumentRoot /home/sk_admin/public/sokikom.com/public

      <Directory /home/sk_admin/public/sokikom.com/public/>
        AllowOverride All
        Require all granted
      </Directory>

      # Log file locations
      LogLevel warn
      ErrorLog  /home/sk_admin/public/sokikom.com/log/error.log
      CustomLog /home/sk_admin/public/sokikom.com/log/access.log combined
    </VirtualHost>
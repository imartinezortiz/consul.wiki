# Basic OS config
Create a ``consul`` user:
```
sudo adduser consul
sudo usermod -a -Gwheel consul
echo "consul:consul" | sudo chpasswd
sudo su consul
cd /home/consul/
```

# Ruby
Ruby installation (source: https://rvm.io/):
```
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
curl -L https://get.rvm.io | bash -s stable
echo '[[ -s "$HOME/.rvm/scripts/rvm" ]] && source "$HOME/.rvm/scripts/rvm"' >> /home/consul/.profile
echo '[[ -s "$HOME/.rvm/scripts/rvm" ]] && source "$HOME/.rvm/scripts/rvm"' >> /home/consul/.bashrc
source $HOME/.rvm/scripts/rvm

rvm get master
rvm install 2.3.2
```

# PostgreSQL
Sources: https://wiki.postgresql.org/wiki/YUM_Installation,  https://yum.postgresql.org/repopackages.php, https://wiki.postgresql.org/wiki/First_steps, https://www.digitalocean.com/community/tutorials/how-to-use-postgresql-with-your-ruby-on-rails-application-on-centos-7

```
sudo sed -i '/\[base\]/aexclude=postgresql*' /etc/yum.repos.d/CentOS-Base.repo
sudo sed -i '/\[updates\]/aexclude=postgresql*' /etc/yum.repos.d/CentOS-Base.repo
sudo yum install -y https://download.postgresql.org/pub/repos/yum/9.6/redhat/rhel-7-x86_64/pgdg-centos96-9.6-3.noarch.rpm
sudo yum install -y postgresql96-server postgresql96-devel postgresql96-contrib
sudo /usr/sbin/update-alternatives --install /usr/bin/initdb pgsql-initdb /usr/pgsql-9.6/bin/initdb 960
sudo /usr/sbin/update-alternatives --install /usr/bin/pg_ctl pgsql-pg_ctl /usr/pgsql-9.6/bin/pg_ctl 960
sudo /usr/sbin/update-alternatives --install /usr/bin/pg_config pgsql-pg_config /usr/pgsql-9.6/bin/pg_config 960

sudo /usr/pgsql-9.6/bin/postgresql96-setup initdb
sudo systemctl enable postgresql-9.6.service
sudo systemctl start postgresql-9.6.service

cat <<EOF | sudo -u postgres psql
CREATE USER consul WITH CREATEDB LOGIN PASSWORD 'consul';
EOF
```

# Consul demo installation

```
curl -sL https://github.com/consul/consul/archive/v0.13.tar.gz | tar -xz
mv consul-0.13/ consul
cd consul
curl -sL https://rpm.nodesource.com/setup_8.x | sudo bash -
sudo yum install -y nodejs

bundle install
cp config/database.yml.example config/database.yml
sed -i 's/host:.*/host: \/var\/run\/postgresql/' config/database.yml
sed -i 's/username:.*/username: consul/' config/database.yml
cp config/secrets.yml.example config/secrets.yml

rake db:create

cat <<EOF | sudo -u postgres psql consul_test
CREATE EXTENSION unaccent;
CREATE EXTENSION pg_trgm;
EOF

cat <<EOF | sudo -u postgres psql consul_development
CREATE EXTENSION unaccent;
CREATE EXTENSION pg_trgm;
EOF

rake db:setup
rake db:dev_seed
RAILS_ENV=test bin/rake db:setup
```

# NGINX + LetsEncrypt
Sources: https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-centos-7, https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-load-balancing-with-ssl-termination

```
sudo yum install -y epel-release
sudo yum install -y nginx
sudo yum systemctl enable nginx
sudo yum systemctl start nginx

sudo yum install -y certbot-nginx
sudo openssl dhparam -out /etc/ssl/certs/dhparam.pem 2048

sudo tee /etc/nginx/conf.d/consul.conf <<'EOF'
# TLS config: https://mozilla.github.io/server-side-tls/ssl-config-generator/?server=nginx-1.12.2&openssl=1.0.2k-fips&hsts=yes&profile=modern
server {
    listen 80;
    listen [::]:80;
		
		server_name consul.example.org;
		
    # Redirect all HTTP requests to HTTPS with a 301 Moved Permanently response.
    return 301 https://$host$request_uri;
}

upstream consul {
  server 127.0.0.1:3000;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;

    # certs sent to the client in SERVER HELLO are concatenated in ssl_certificate
    ssl_certificate /etc/letsencrypt/live/consul.example.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/consul.example.org/privkey.pem;
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:50m;
    ssl_session_tickets off;

		ssl_dhparam /etc/ssl/certs/dhparam.pem;
		
    # modern configuration. tweak to your needs.
    ssl_protocols TLSv1.2;
    ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256';
    ssl_prefer_server_ciphers on;

    # HSTS (ngx_http_headers_module is required) (15768000 seconds = 6 months)
    add_header Strict-Transport-Security max-age=15768000;

    # OCSP Stapling ---
    # fetch OCSP records from URL in ssl_certificate and cache them
    ssl_stapling on;
    ssl_stapling_verify on;

    ## verify chain of trust of OCSP response using Root CA and Intermediate certs
    ssl_trusted_certificate /etc/letsencrypt/live/consul.example.org/chain.pem;

    resolver 8.8.8.8 8.8.4.4 valid=86400s;

    server_name consul.example.org; 
    root /home/consul/consul/public;

    location / {
        proxy_pass http://consul;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF



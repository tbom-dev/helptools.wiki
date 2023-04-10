### \# Initial Server Setup
1. Instructions:
> https://www.digitalocean.com/community/tutorials/initial-server-setup-with-centos-8

### \# Git
1. Instructions:
> https://www.digitalocean.com/community/tutorials/how-to-install-git-on-centos-8

### \# NGINX
1. Install packges:
> `dnf install epel-release vim curl wget tree perl perl-devel perl-ExtUtils-Embed libxslt libxslt-devel libxml2 libxml2-devel gd gd-devel`

2. Development Tools:
> `dnf groupinstall -y 'Development Tools'`

3. Download packges:
> `wget https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.42/pcre2-10.42.tar.gz`
> `tar xzvf pcre2-10.42.tar.gz`
> `wget https://zlib.net/zlib-1.2.13.tar.gz`
> `tar xzvf zlib-1.2.13.tar.gz`
> ẁget https://www.openssl.org/source/openssl-3.0.8.tar.gz`
> `tar xzvf openssl-3.0.8.tar.gz`

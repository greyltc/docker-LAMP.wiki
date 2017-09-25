Normally we run the container like this:
`docker run --name lamp -p 443:443 -d greyltc/lamp` and it uses the default self-generated ssl certificate files.

If the docker host machine has proper global DNS bindings and a firewall setup to allow access from the internet to your.domain.tld over port 443, then you can use this method to fetch valid certificate files for your domain from [Let's Encrypt](https://letsencrypt.org/).

Just run the container like this:
```
docker run -e DO_SSL_LETS_ENCRYPT_FETCH=true -e EMAIL=you@some.domain -h your.domain.tld --name lamp -p 443:443 -d greyltc/lamp
```
and it will fetch and install ssl certs into the container at /etc/letscencrypt that shouldn't give you any browser warnings.
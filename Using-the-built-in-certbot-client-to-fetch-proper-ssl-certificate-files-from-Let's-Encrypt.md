Normally we run the container like this:
`docker run --name lamp -p 443:443 -d greyltc/lamp`

If the host machine has proper global DNS bindings and a firewall setup to allow access from the internet to your.domain.tld over port 443, then you can use this method to fetch valid certificate files for your domain from [Let's Encrypt](https://letsencrypt.org/)


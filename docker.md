pihole on Mac

docker run -d --name pihole -p 53:53/tcp -p 53:53/udp -p 80:80/tcp -e TZ="Europe/Zurich" -e FTLCONF_webserver_api_password=Pimmel -e FTLCONF_dns_listeningMode="all" -v "$(pwd)/etc-pihole:/etc/pihole" -v "$(pwd)/etc-dnsmasq.d:/etc/dnsmasq.d" --restart=unless-stopped pihole/pihole:latest
c17d928b445e51f36d9059dba992cc4541d1bc576012a5fe35bd9f2cc1cfd082


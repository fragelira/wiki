

# dependecies
sudo apt install docker.io
sudo apt install curl
curl -s -S -L https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh | sh -s -- -v







# command
sudo mkdir -p /opt/adguardhome/work
sudo mkdir -p /opt/adguardhome/conf

sudo docker run -d \
  --name adguardhome \
  --restart unless-stopped \
  -v /opt/adguardhome/work:/opt/adguardhome/work \
  -v /opt/adguardhome/conf:/opt/adguardhome/conf \
  -p 53:53/tcp \
  -p 53:53/udp \
  -p 1280:80/tcp \
  -p 3000:3000/tcp \
  -p 12443:443/tcp \
  -p 443:443/udp \
  -p 784:784/udp \
  -p 8853:8853/udp \
  adguard/adguardhome


  
# start
echo -e "nameserver 127.0.0.1" | sudo tee /etc/resolv.conf


# confirm
root@dns:~# nslookup google.com
Server:         127.0.0.1
Address:        127.0.0.1#53
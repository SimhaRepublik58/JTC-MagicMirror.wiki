sudo nano /etc/dhcpcd.conf
static domain_name_servers=8.8.4.4 8.8.8.8
sudo service dhcpcd restart
To check -> sudo nano /etc/resolv.conf
sudo apt-get install dnsutils
To check -> dig google.co.in
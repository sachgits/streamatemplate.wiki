# network bug
pods are unable to communicate using https due to an error highlighted [here pull166](https://github.com/gshipley/installcentos/pull/166)
here are steps i used for the hack
as root
* > ## systemctl stop dnsmasq.service ##not sure if has any effect to be updated soon
* > /etc/NetworkManager/dispatcher.d/99-origin-dns.sh
* > systemctl restart NetworkManager

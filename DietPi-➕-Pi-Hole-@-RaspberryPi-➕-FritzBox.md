# DietPi

* Download: https://dietpi.com/#download
* Installation: https://dietpi.com/phpbb/viewtopic.php?f=8&t=9#p9

## Configuration

`dietpi-config`:
* set static IP address
* set language/region correctly

# Pi-Hole

Installation via DietPi: `dietpi-software`

## Configuration

`<IP of Raspi>/admin` -> Login -> Settings

* Upstream DNS servers: `217.0.43.65`, `217.0.43.81` (Deutsche Telekom)
* Conditional Forwarding: `<IP of FritzBox>`, `fritz.box`

# FritzBox (Fritz!OS 07.01)

* Internet -> Zugangsdaten -> DNS Server -> Vom Internetanbieter verwenden
* Heimnetz -> Netzwerk -> Netzwerkeinstellungen -> DNS Rebind-Schutz: <IP of Raspi>
* Heimnetz -> Netzwerk -> Netzwerkeinstellungen -> IPv4-Adressen -> Lokaler DNS Server: <IP of Raspi>

# Possible Problems / Workarounds

## Clients get wrong DNS Server

There is a second DNS server in your network, e.g. an old router with OpenWRT.  
Disable DNS server. OpenWRT:
* System -> StartUp: Disable `odhcp` and `dnsmasq` services
* Network -> Interfaces -> <Network interface> Edit -> DHCP Server

## IPv6 problems

Use Android tools like `Net Analyzer` to get more informations about current Android network settings.  
Use Android tools like `IPv6 and More` to get IPv4 and IPv6 addresses and manufacturer in your network (helpful to find concurrent DHCP/DNS server).  
Disable IPv6 in FritzBox (Internet -> Zugangsdaten -> IPv6) and DietPi.
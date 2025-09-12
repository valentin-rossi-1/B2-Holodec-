# B2-Holodec-
# Projet Holodeck USS Enterprise-D

## Architecture réseau déployée

### Topologie réseau hybride
- **Interface WAN (ens33)** : 192.168.175.131/24 - Connectivité Internet via NAT VMware
- **Interface LAN (ens34)** : 172.16.0.1/16 - Segment Host-only pour services internes
- **Clients réseau** : Holodec-Client (172.16.0.10/16), Windows host (172.16.0.50/16)

## Services d'infrastructure réseau

### Serveur DHCP (ISC DHCP Server)
- Pool d'adresses : 172.16.0.50-172.16.0.200/16
- Réservation statique : 00:0c:29:1b:1e:46 → 172.16.0.10
- Options distribuées : gateway 172.16.0.1, DNS 172.16.0.1, domaine starfleet.lan
- Interface d'écoute : ens34

### Serveur DNS (BIND9)
- Zone autoritaire : starfleet.lan
- Enregistrements wildcard : *.starfleet.lan → 172.16.0.1
- Forwarders : 1.1.1.1, 8.8.8.8 pour résolution externe
- Résolution inverse configurée pour 172.16.0.0/16

## Stack applicative web

### Serveur HTTP/HTTPS (Nginx 1.28.0)
- Virtual hosts configurés : www7.starfleet.lan, www8.starfleet.lan, php.starfleet.lan
- Certificats SSL wildcard autosignés : *.starfleet.lan
- Redirection HTTP→HTTPS systématique (code 301)
- FastCGI proxy vers PHP-FPM

### Environnement PHP multi-version
- PHP 7.4-FPM : Backend pour www7.starfleet.lan
- PHP 8.3-FPM : Backend pour www8.starfleet.lan et php.starfleet.lan
- Extension php8.3-ldap activée pour authentification LDAP

### SGBD relationnel
- MariaDB 11.4.8 avec authentification socket Unix
- Interface d'administration : phpMyAdmin accessible via php.starfleet.lan
- Configuration dbconfig-common intégrée

## Annuaire d'entreprise et authentification

### Serveur LDAP (OpenLDAP/slapd)
- Backend MDB avec base DN : dc=starfleet,dc=lan
- Schémas activés : core, cosine, nis, inetorgperson
- Structure organisationnelle : ou=starsheep_destroyer
- Groupes POSIX : cn=general (gid=500), cn=colonel (gid=501)
- Utilisateurs : dreyel (Colonel, uid=1000), cdegaule (General, uid=1001)
- Écoute sur ports 389 (LDAP) IPv4/IPv6

### Système d'authentification web
- Classe PHP StarfleetLDAPAuth pour intégration LDAP
- Authentification basée sur ldap_bind() avec filtre uid
- Gestion de sessions PHP sécurisées avec regenerate_id
- Protection par chroot des pages www8.starfleet.lan
- Redirection automatique vers formulaires de connexion

## Services de transfert de fichiers

### Serveur FTP (vsftpd)
- Configuration sécurisée : anonymous_enable=NO, chroot_local_user=YES
- Mode passif activé : ports 40000-50000
- Chroot jail : /home/ftp/$USER avec isolation utilisateur
- Liste blanche d'accès : dreyel, cdegaule uniquement
- Logs détaillés : /var/log/vsftpd.log
- Bannière système personnalisée USS Enterprise-D

## État des services et ports réseau

### Services actifs écoutant
- **TCP/22** : OpenSSH (administration)
- **TCP/53** : BIND9 DNS
- **TCP/80,443** : Nginx HTTP/HTTPS
- **TCP/389** : OpenLDAP
- **TCP/3306** : MariaDB (socket local)
- **UDP/67** : ISC DHCP Server
- **TCP/21** : vsftpd FTP


---

## Schéma d'architecture

```
Internet (NAT)
    |
192.168.175.131 (WAN)
    |
[Holodec-Serveur] ---- 172.16.0.1 (LAN) ---- [Clients réseau]
    |                                              |
Services:                                   172.16.0.10 (Client)
- DNS/DHCP                                  172.16.0.50 (Windows)
- Nginx/PHP                                
- MariaDB/phpMyAdmin
- OpenLDAP
- vsftpd
```

## Accès aux services

| Service | URL/Accès | Authentification |
|---------|-----------|------------------|
| Site PHP 7.4 | https://www7.starfleet.lan | Libre |
| Site PHP 8.3 | https://www8.starfleet.lan | LDAP requis |
| phpMyAdmin | https://php.starfleet.lan | MariaDB |
| FTP | ftp://172.16.0.1:21 | En cours |
| SSH | ssh://172.16.0.1:22 | Système |

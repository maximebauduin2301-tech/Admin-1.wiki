# Troubleshooting DNS - Situation 2

**Auteur :** Bauduin Maxime
**Date :** 27/11/2026
**Exercice :** situation 2
**Usage des IAGs :** oui, voir le compte-rendu à la fin du rapport.

---

## 1. Bug Report

### Le système

Le réseau est celui des TPs (woodytoys.lab) :

![[Topologie](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/1-topologie.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/1-topologie.png)

- dhcp : 192.168.0.1 (isc-dhcp-server)
- resolver : 192.168.0.2 (BIND), c'est le DNS que les clients utilisent
- soa : 192.168.0.3 (BIND), c'est le serveur qui a les zones woodytoys.lab et 0.168.192.in-addr.arpa
- www : 192.168.0.4, mail : 192.168.0.5
- direction et atelier : clients en DHCP
- router : 192.168.0.254 côté LAN, eth0 vers Internet

Les machines sont des conteneurs Docker Ubuntu 20.04, BIND 9.18.30, dans GNS3 2.2.61.

J'ai fait l'exercice chez moi et pas à l'école. Comme je n'avais pas les images Docker du cours, j'ai dû les recréer (Ubuntu 20.04 + bind9, isc-dhcp, net-tools...). Les fichiers de config sont ceux du projet. J'ai aussi remplacé le nuage Internet par un nœud NAT et activé le NAT sur le router à la main.

### Comment reproduire

1. Démarrer tous les nœuds
2. Lancer `named -g` sur soa et resolver, `dhcpd -d eth0` sur dhcp
3. Sur direction, faire `dhclient eth0` puis essayer de résoudre www.woodytoys.lab et www.google.com

### Le bug

Normalement le directeur devrait pouvoir accéder aux noms de l'entreprise et à Internet. Ici, Internet marche mais www.woodytoys.lab ne se résout pas (NXDOMAIN), donc il ne peut pas accéder aux services de l'entreprise.

---

## 2. Collecte des symptômes

### 2.1 Configuration du client (ip a, ip route, resolv.conf) sur direction

Ce que j'attends : une IP entre .10 et .100, la route par défaut vers 192.168.0.254 et nameserver 192.168.0.2.

![[Config client](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.1-config-client.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.1-config-client.png)

Le client a bien une IP (192.168.0.12, le .10 vient d'un premier essai de dhclient), la route par défaut passe par le router et il utilise bien le resolver 192.168.0.2. Donc le client est bien configuré, le problème n'est pas là.

### 2.2 Ping depuis direction

J'ai pingé le resolver, soa et 8.8.8.8 (une IP et pas un nom pour ne pas utiliser le DNS). Normalement tout doit répondre.

![[Ping](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.2-ping.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.2-ping.png)

Tout répond. Le premier ping vers 8.8.8.8 ne marchait pas parce que je n'avais pas encore activé le NAT sur le router, ça n'a rien à voir avec le bug. Le réseau fonctionne, donc le problème vient sûrement du DNS. Je remarque aussi que soa répond au ping.

### 2.3 dig depuis direction

J'ai testé un nom Internet et un nom interne. Je regarde le status, la section ANSWER et le temps de réponse.

**dig www.google.com**

![[dig google](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.3a-dig-google-avant.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.3a-dig-google-avant.png)

status NOERROR avec 8 adresses. Donc le resolver fonctionne et va bien sur Internet. J'ai aussi vu que la deuxième fois, le TTL est passé de 300 à 235 et le temps de 72 ms à 1 ms : c'est parce que le resolver avait gardé la réponse dans son cache.

**dig www.woodytoys.lab**

![[dig woodytoys](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.3b-dig-woodytoys-avant.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.3b-dig-woodytoys-avant.png)

Ici j'ai NXDOMAIN, et pas de section ANSWER. Dans la section AUTHORITY on voit `.` et `a.root-servers.net`, donc ce n'est pas soa qui a répondu mais les serveurs racine d'Internet, qui disent que .lab n'existe pas. Seul soa connaît les noms de woodytoys.lab, donc le resolver n'a pas réussi à avoir la réponse de soa.

### 2.4 dig directement vers soa (depuis direction)

`dig @192.168.0.3 www.woodytoys.lab` pour interroger soa sans passer par le resolver. Normalement je devrais avoir NOERROR avec le flag aa et 192.168.0.4.

![[dig soa](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.4-dig-soa-direct-avant.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.4-dig-soa-direct-avant.png)

J'ai "connection refused". La machine soa est là (elle répondait au ping) mais il n'y a rien qui écoute sur le port 53 à cette adresse.

### 2.5 netstat

`netstat -tulpn` montre les ports en écoute (t = TCP, u = UDP, l = en écoute, p = programme, n = numéros).

**Sur soa :** normalement named doit écouter sur 192.168.0.3:53.

![[netstat soa](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.5a-ipa-netstat-soa-avant.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.5a-ipa-netstat-soa-avant.png)

Avec ip a on voit que soa a bien l'adresse 192.168.0.3 sur eth0. Mais named écoute seulement sur 127.0.0.1:53 (le 953 c'est rndc). Il n'y a pas de 192.168.0.3:53, c'est pour ça que j'avais "connection refused".

J'ai aussi testé `dig @127.0.0.1 www.woodytoys.lab` sur soa :

![[dig soa local](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.5b-dig-soa-localhost.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.5b-dig-soa-localhost.png)

Là ça marche (NOERROR, aa, 192.168.0.4). Donc named marche et la zone est bonne, c'est seulement l'adresse d'écoute qui pose problème.

**Sur resolver, pour comparer :**

![[netstat resolver](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.5c-netstat-resolver.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.5c-netstat-resolver.png)

Le resolver écoute sur 127.0.0.1:53 et aussi sur 192.168.0.2:53, c'est ce que soa devrait faire aussi.

### 2.6 Wireshark sur le lien resolver - Switch

J'ai vidé le cache du resolver (`rndc flush`), lancé la capture avec le filtre `dns || icmp` et fait `dig www.woodytoys.lab` sur direction. Normalement on devrait voir la question du client, le resolver qui demande à soa, soa qui répond et le resolver qui répond au client.

![[Wireshark avant](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.6-wireshark-avant.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.6-wireshark-avant.png)

Ce que je vois :
- paquet 1 : direction demande www.woodytoys.lab au resolver
- paquet 2 : le resolver demande à soa (192.168.0.3)
- paquet 4 : soa répond avec un ICMP "Destination unreachable (Port unreachable)", donc il refuse
- paquets 3, 5, 6, 7 : le resolver va demander aux serveurs racine (193.0.14.129, une adresse publique donc sur Internet) qui répondent "No such name"
- paquet 8 : le resolver renvoie "No such name" au client

Le paquet 4 confirme que soa n'écoute pas sur 192.168.0.3:53. Comme le refus est immédiat, le resolver passe direct aux serveurs racine, c'est pour ça que j'ai NXDOMAIN rapidement.

### 2.7 Logs

**Lignes "listening" de resolver et soa :**

![[Logs listening](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.7a-logs-listening-resolver-vs-soa.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.7a-logs-listening-resolver-vs-soa.png)

**Log de soa :**

![[Log soa](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.7b-log-soa.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.7b-log-soa.png)

soa écoute seulement sur `lo, 127.0.0.1#53`, alors que le resolver écoute sur lo et sur eth0 (192.168.0.2). Les zones de soa sont bien chargées (woodytoys.lab et 0.168.192.in-addr.arpa), donc les zones ne sont pas le problème. Les lignes "network unreachable" avec des adresses 2001:... c'est de l'IPv6, qu'il n'y a pas dans le labo.

**Log du resolver :**

![[Log resolver](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.7c-log-resolver.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/2.7c-log-resolver.png)

On voit `timed out resolving 'www.woodytoys.lab/A/IN': 192.168.0.3#53`, donc le resolver n'arrive pas à avoir la réponse de soa.

---

## 3. Identification du problème

Ce que j'ai trouvé :
- le client est bien configuré et le réseau marche (ping ok)
- les noms Internet marchent, donc le resolver fonctionne
- les noms internes donnent NXDOMAIN, et la réponse vient des serveurs racine et pas de soa
- soa répond au ping mais refuse les connexions sur le port 53
- netstat et les logs montrent que named sur soa n'écoute que sur 127.0.0.1
- en local sur soa, la résolution marche
- dans Wireshark, soa répond au resolver avec un ICMP port unreachable

**Hypothèse :** named sur soa écoute seulement sur 127.0.0.1 et pas sur 192.168.0.3. Les autres machines ne peuvent donc pas l'interroger. Quand le resolver lui demande un nom de woodytoys.lab, soa refuse, alors le resolver demande à Internet, qui répond que .lab n'existe pas. Pour google.com, le resolver ne passe pas par soa, c'est pour ça que ça marche.

L'adresse d'écoute se configure avec `listen-on` dans named.conf, donc je vais vérifier ça.

`grep -n "listen-on" /etc/bind/named.conf` sur soa :

![[Config](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/3-config-listen-on.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/3-config-listen-on.png)

Ligne 8 : `listen-on { 127.0.0.1; };`. Il manque 192.168.0.3, mon hypothèse est confirmée.

---

## 4. Solution

Sur soa :

1. J'ai fait une copie du fichier : `cp /etc/bind/named.conf /etc/bind/named.conf.bak`
2. J'ai ajouté 192.168.0.3 dans listen-on (j'ai utilisé sed parce que nano ne marchait pas bien dans la console GNS3) :
   ```
   sed -i 's/listen-on { 127.0.0.1; };/listen-on { 127.0.0.1; 192.168.0.3; };/' /etc/bind/named.conf
   ```
3. `named-checkconf` pour vérifier la syntaxe (pas de message = ok)
4. J'ai redémarré named : `pkill named` puis `named -g > /var/log/named.log 2>&1 &`

![[Config corrigée](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/4.1-config-corrigee.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/4.1-config-corrigee.png)

Sur resolver : `rndc flush` pour vider le cache, sinon il garde le NXDOMAIN en mémoire.

### Vérification

soa écoute maintenant aussi sur eth0 :

![[Redémarrage](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/4.2-redemarrage-soa.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/4.2-redemarrage-soa.png)

<!-- screenshot netstat -tulpn sur soa après correction -->

`dig @192.168.0.3 www.woodytoys.lab` depuis direction : NOERROR avec aa et 192.168.0.4 (avant : connection refused)

![[dig soa après](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/4.3-dig-soa-direct-apres.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/4.3-dig-soa-direct-apres.png)

`dig www.woodytoys.lab` depuis direction : NOERROR et 192.168.0.4, le problème est réglé.

![[dig woodytoys après](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/4.4-dig-woodytoys-apres.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/4.4-dig-woodytoys-apres.png)

`dig www.google.com` : ça marche toujours.

![[dig google après](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/4.5-dig-google-apres.png)](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/4.5-dig-google-apres.png)

[Wireshark après](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/4.6-wireshark-apres.png) la correction :

![Wireshark après](https://github.com/maximebauduin2301-tech/Admin-1/raw/main/images/4.6-wireshark-apres.png)

Maintenant le resolver demande à soa (paquet 2) et soa répond avec 192.168.0.4 (paquet 3). Il n'y a plus d'ICMP et plus de requête aux serveurs racine pour woodytoys.lab. Le client reçoit la bonne réponse (paquet 5). Les paquets NS Root c'est le resolver qui redemande les serveurs racine après le flush, et les ARP c'est normal.

---

## Usage de l'IAG

J'ai utilisé Claude (Anthropic) pendant tout l'exercice :
- pour installer GNS3 et la GNS3 VM chez moi (problèmes de virtualisation, images Docker, NAT)
- pour comprendre le DNS : la différence entre soa et resolver, le cache, les flags et les status de dig
- pour me guider : il me disait quelle commande faire et m'expliquait les options, je lui envoyais mes résultats et on les interprétait ensemble
- pour rédiger le rapport : il a fait une première version à partir de mes résultats, que j'ai relue et simplifiée

Exemples de questions que j'ai posées :
- "avant toute chose j'aimerais comprendre le rôle de soa"
- "j'aimerais que tu m'expliques chaque commande"
- "où est-ce que l'on voit qu'il demande à internet ?"
- "que fait le -n du grep ?"

<!-- ajoute le lien de partage de la conversation si possible -->
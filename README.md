# Déploiement d'une supervision PRTG sur Windows et Debian

> Documentation réalisée à partir d'un TP de BTS SIO – option SISR.  
> Objectif : installer PRTG Network Monitor sur Windows, ajouter un serveur Debian dans la supervision et contrôler sa disponibilité ainsi que ses ressources via Ping, HTTP et SSH.

## Sommaire

- [1. Présentation du projet](#1-présentation-du-projet)
- [2. Architecture du laboratoire](#2-architecture-du-laboratoire)
- [3. Installation de PRTG sur Windows](#3-installation-de-prtg-sur-windows)
- [4. Configuration réseau](#4-configuration-réseau)
- [5. Préparation du serveur Debian](#5-préparation-du-serveur-debian)
- [6. Ajouter le serveur Debian dans PRTG](#6-ajouter-le-serveur-debian-dans-prtg)
- [7. Ajouter un capteur HTTP](#7-ajouter-un-capteur-http)
- [8. Préparer l'accès SSH](#8-préparer-laccès-ssh)
- [9. Configurer les identifiants SSH dans PRTG](#9-configurer-les-identifiants-ssh-dans-prtg)
- [10. Ajouter des capteurs SSH](#10-ajouter-des-capteurs-ssh)
- [11. Vérifier la supervision](#11-vérifier-la-supervision)
- [12. Dépannage](#12-dépannage)
- [13. Sécurité et bonnes pratiques](#13-sécurité-et-bonnes-pratiques)
- [14. Ressources](#14-ressources)

---

## 1. Présentation du projet

**PRTG Network Monitor** est une solution de supervision informatique éditée par Paessler. Elle permet de surveiller des serveurs, équipements réseau, applications et services à l'aide de capteurs (*sensors*).

Dans ce TP, PRTG est installé sur une machine Windows et utilisé pour superviser un serveur Debian hébergeant Apache2.

Les objectifs sont de :

- installer et accéder à l'interface Web de PRTG ;
- intégrer le serveur Debian dans l'infrastructure de supervision ;
- vérifier sa disponibilité avec un capteur Ping ;
- contrôler la réponse du serveur Web avec un capteur HTTP ;
- superviser les ressources Linux à l'aide de capteurs SSH, notamment la mémoire et l'espace disque.

## 2. Architecture du laboratoire

Le laboratoire utilise deux machines sur le même réseau local :

| Machine | Système | Rôle | Adresse IP |
|---|---|---|---|
| `SRV-PRTG` | Windows | Serveur PRTG Network Monitor | `192.168.10.30` |
| `SRV-WEB` | Debian | Serveur Apache2 supervisé et serveur SSH | `192.168.10.20` |

Masque de sous-réseau : `255.255.255.0` (`/24`).

Les deux machines doivent pouvoir communiquer. Le serveur Debian doit notamment être accessible depuis le serveur PRTG sur les ports nécessaires aux capteurs utilisés.

## 3. Installation de PRTG sur Windows

### 3.1 Télécharger PRTG

Depuis le serveur Windows :

1. Ouvrir le site officiel de Paessler : [https://www.paessler.com/prtg](https://www.paessler.com/prtg).
2. Accéder à la page de téléchargement.
3. Télécharger l'installateur Windows de PRTG Network Monitor.
4. Exécuter le fichier téléchargé avec un compte disposant des droits nécessaires.
5. Suivre les étapes de l'assistant d'installation.

Utiliser une version adaptée à l'environnement et consulter les conditions de licence de l'édition choisie.

### 3.2 Accéder à l'interface Web

À la fin de l'installation, ouvrir l'interface Web locale de PRTG. L'adresse et le port exacts sont indiqués par l'assistant d'installation.

Dans un navigateur sur le serveur PRTG, l'accès local peut notamment être proposé sous la forme :

```text
http://127.0.0.1
```

Si PRTG utilise un port personnalisé ou HTTPS, reprendre l'URL affichée par l'installation.

Se connecter avec le compte administrateur configuré pendant l'installation, puis vérifier que le tableau de bord s'affiche.

## 4. Configuration réseau

### 4.1 Configurer l'adresse IP du serveur Windows

Le serveur PRTG doit être dans le même sous-réseau que le serveur Debian.

Exemple de configuration IPv4 du serveur Windows :

| Paramètre | Valeur |
|---|---|
| Adresse IP | `192.168.10.30` |
| Masque | `255.255.255.0` |
| Passerelle | À renseigner selon le laboratoire |
| DNS | À renseigner selon le laboratoire |

Dans Windows, ouvrir les paramètres de la carte réseau, accéder aux propriétés IPv4 et renseigner l'adresse statique.

Vérifier la configuration :

```powershell
ipconfig
```

### 4.2 Tester la communication réseau

Depuis Windows, ouvrir l'invite de commandes :

```cmd
ping 192.168.10.20
```

Des réponses indiquent que le serveur Debian est joignable par ICMP.

> **Sécurité :** le TP d'origine montre la désactivation du pare-feu Windows Defender pour permettre les tests Ping. Cette méthode n'est pas recommandée. Il vaut mieux conserver le pare-feu activé et créer une règle entrante limitée autorisant les requêtes ICMP nécessaires, ainsi que les flux requis par PRTG.

## 5. Préparation du serveur Debian

Les commandes de cette partie sont exécutées sur `SRV-WEB` (`192.168.10.20`).

### 5.1 Vérifier l'adresse IP

```bash
ip -br address
```

Vérifier que l'adresse attendue est bien `192.168.10.20/24`.

### 5.2 Vérifier Apache2

Contrôler l'état du serveur Web :

```bash
systemctl status apache2
```

Si Apache2 n'est pas installé :

```bash
apt update
apt install apache2 -y
systemctl enable --now apache2
```

Depuis un navigateur ou depuis le serveur PRTG, ouvrir :

```text
http://192.168.10.20
```

La page Web par défaut d'Apache doit être accessible.

## 6. Ajouter le serveur Debian dans PRTG

Dans l'interface Web de PRTG :

1. Accéder à l'arborescence des équipements.
2. Sélectionner le groupe dans lequel ajouter le serveur.
3. Choisir l'action d'ajout d'un équipement (*Add Device*).
4. Renseigner les paramètres de l'équipement :

| Champ | Valeur |
|---|---|
| Nom de l'équipement | `SRV-WEB` |
| Adresse IPv4 / nom DNS | `192.168.10.20` |
| Groupe | Groupe Linux ou groupe de laboratoire |
| Étiquettes | Facultatif, par exemple `linux` et `web` |

5. Enregistrer l'équipement.

### 6.1 Ajouter un capteur Ping

Sur l'équipement `SRV-WEB` :

1. Cliquer sur l'ajout d'un capteur (*Add Sensor*).
2. Rechercher `Ping`.
3. Sélectionner le capteur Ping adapté.
4. Valider sa création.

Le capteur Ping vérifie la disponibilité réseau de la machine au moyen de requêtes ICMP.

Un état vert indique que le serveur répond aux tests ; un état en erreur peut indiquer une machine indisponible ou un filtrage ICMP.

## 7. Ajouter un capteur HTTP

Le capteur HTTP permet de vérifier que le serveur Web répond à une requête HTTP.

Sur l'équipement `SRV-WEB` :

1. Ajouter un capteur.
2. Rechercher le capteur `HTTP`.
3. Renseigner les paramètres :

| Paramètre | Exemple |
|---|---|
| Nom du capteur | `HTTP` |
| URL | `http://192.168.10.20` |
| Méthode | `GET` |
| Délai d'expiration | `60` secondes (à adapter) |

4. Enregistrer le capteur.

PRTG effectue alors périodiquement une requête HTTP vers le serveur Web. Un capteur en état OK indique que la vérification configurée a réussi.

> Si le serveur utilise HTTPS, renseigner une URL `https://` et utiliser le capteur et les paramètres adaptés au certificat et à la configuration TLS du laboratoire.

## 8. Préparer l'accès SSH

Les capteurs SSH de PRTG permettent de collecter des informations sur un système Linux distant. Le serveur Debian doit donc disposer d'un service SSH accessible.

### 8.1 Installer le serveur SSH

Sur `SRV-WEB` :

```bash
apt update
apt install openssh-server procps -y
```

Le paquet `procps` fournit notamment des outils système utilisés par certaines vérifications Linux.

### 8.2 Activer et démarrer SSH

```bash
systemctl enable --now ssh
```

Vérifier le service :

```bash
systemctl status ssh
```

Le service doit être actif (`active (running)`).

### 8.3 Créer un compte dédié à la supervision

Créer un compte spécifique pour les connexions de supervision :

```bash
adduser prtg
```

Définir un mot de passe robuste lorsque l'assistant le demande.

Ce compte doit être réservé à PRTG. Il ne faut pas utiliser le compte `root` pour les connexions SSH de supervision.

> Les droits nécessaires dépendent des capteurs choisis et de leur méthode de collecte. Accorder uniquement les permissions indispensables. Ne pas ajouter automatiquement le compte au groupe `sudo` et ne pas lui attribuer des droits administrateur complets sans justification.

## 9. Configurer les identifiants SSH dans PRTG

Dans l'interface Web de PRTG :

1. Ouvrir l'équipement `SRV-WEB`.
2. Accéder à ses paramètres.
3. Rechercher les informations d'identification pour les systèmes Linux/Unix utilisant SSH.
4. Sélectionner l'authentification par mot de passe ou par clé privée selon la politique retenue.
5. Renseigner les informations du compte dédié :

| Paramètre | Valeur |
|---|---|
| Nom d'utilisateur | `prtg` |
| Authentification | Mot de passe ou clé privée |
| Port SSH | `22` |
| Protocole WebM | Valeur adaptée à la configuration PRTG |

6. Enregistrer les paramètres.

Le mot de passe ou la clé privée ne doit pas être ajouté à la documentation publique ni à un dépôt GitHub.

## 10. Ajouter des capteurs SSH

Une fois les identifiants configurés, ajouter les capteurs nécessaires sur l'équipement `SRV-WEB`.

### 10.1 Capteur de mémoire via SSH

1. Cliquer sur `Add Sensor`.
2. Rechercher un capteur de mémoire Linux/Unix utilisant SSH, par exemple `Memory (SSH)` ou son équivalent selon la version de PRTG.
3. Sélectionner le capteur.
4. Vérifier qu'il utilise les identifiants SSH configurés sur l'équipement.
5. Valider son ajout.

Ce capteur permet de suivre l'utilisation de la mémoire du serveur Linux.

### 10.2 Capteur d'espace disque via SSH

1. Ajouter un nouveau capteur.
2. Rechercher `Disk Free (SSH)` ou `Free Disk Space (SSH)`.
3. Sélectionner le capteur adapté.
4. Vérifier les paramètres et les identifiants SSH.
5. Enregistrer.

Ce capteur permet de surveiller l'espace disque disponible sur le serveur Linux.

> Les noms exacts et la disponibilité des capteurs peuvent varier selon la version de PRTG et l'édition utilisée. Se référer à la documentation Paessler correspondant à l'installation.

## 11. Vérifier la supervision

Après l'ajout des capteurs, revenir sur l'équipement `SRV-WEB` dans PRTG et contrôler les états.

| Capteur | Ce qu'il vérifie | Résultat attendu |
|---|---|---|
| Ping | Disponibilité réseau | Réponse ICMP |
| HTTP | Réponse du serveur Web | Requête HTTP réussie |
| Memory (SSH) | Utilisation de la mémoire | Valeurs collectées |
| Disk Free (SSH) | Espace disque disponible | Valeurs collectées |

Les capteurs doivent commencer à collecter les données après leur création. Le premier résultat peut nécessiter d'attendre le prochain cycle de mesure.

## 12. Dépannage

### Le serveur Debian ne répond pas au Ping

Vérifier :
- l'adresse IP et le masque des deux machines ;
- la connectivité entre les deux serveurs ;
- les règles du pare-feu Windows et Debian ;
- l'autorisation des requêtes ICMP.

### Le capteur HTTP est en erreur

Sur Debian :

```bash
systemctl status apache2
```

Tester localement :

```bash
curl -I http://localhost
```

Tester depuis le serveur PRTG :

```text
http://192.168.10.20
```

Vérifier l'URL, le protocole HTTP/HTTPS et les règles de filtrage réseau.

### Le capteur SSH ne fonctionne pas

Sur Debian :

```bash
systemctl status ssh
```

Vérifier que le port TCP `22` est accessible depuis le serveur PRTG et que les identifiants configurés sont corrects.

Tester une connexion depuis un terminal Windows disposant d'un client SSH :

```powershell
ssh prtg@192.168.10.20
```

Si l'authentification échoue, vérifier le compte, le mot de passe ou la clé et les journaux SSH :

```bash
journalctl -u ssh -n 50 --no-pager
```

### Les capteurs SSH ne collectent pas certaines métriques

Vérifier les permissions du compte `prtg`, la disponibilité des commandes nécessaires et les messages d'erreur affichés dans les détails du capteur PRTG. Ne pas résoudre le problème en donnant automatiquement des droits `root` au compte.

## 13. Sécurité et bonnes pratiques

- Garder le pare-feu Windows Defender activé.
- Autoriser uniquement les flux nécessaires entre le serveur PRTG et les équipements supervisés.
- Limiter l'accès SSH au serveur PRTG ou au réseau d'administration.
- Utiliser un compte dédié à la supervision avec des droits minimaux.
- Préférer l'authentification SSH par clé lorsque cela est possible et correctement géré.
- Utiliser HTTPS pour accéder à l'interface PRTG lorsque l'environnement le permet.
- Ne jamais publier de mots de passe, clés privées ou informations sensibles dans un dépôt public.
- Mettre à jour PRTG et les systèmes supervisés.
- Sauvegarder la configuration PRTG.

## 14. Ressources

- [Site officiel Paessler PRTG](https://www.paessler.com/prtg)
- [Documentation PRTG Network Monitor](https://www.paessler.com/manuals/prtg)
- [Base de connaissances Paessler](https://kb.paessler.com/)
- [Documentation Debian](https://www.debian.org/doc/)
- [Documentation OpenSSH](https://www.openssh.com/manual.html)
- [Documentation Apache HTTP Server](https://httpd.apache.org/docs/)

---

## Informations sur le TP

- **Formation :** BTS SIO – option SISR
- **Sujet :** Mise en place d'une supervision avec PRTG Network Monitor
- **Serveur de supervision :** Windows – `192.168.10.30`
- **Serveur supervisé :** Debian – `192.168.10.20`
- **Services supervisés :** Ping, HTTP, SSH, mémoire et espace disque
- **Auteurs du TP d'origine :** Mohamed MIQYASS et Aymen AMALAL
- **Date :** À compléter

## Captures d'écran

Ajouter les captures réalisées pendant le TP dans un dossier `images/` du dépôt GitHub.

Exemple d'organisation :

```text
images/
├── 01-installation-prtg.png
├── 02-configuration-ip-windows.png
├── 03-ajout-equipement-linux.png
├── 04-capteur-ping.png
├── 05-capteur-http.png
├── 06-installation-ssh-debian.png
├── 07-identifiants-ssh-prtg.png
├── 08-capteur-memoire-ssh.png
└── 09-capteur-espace-disque-ssh.png
```

Pour afficher une capture dans le README :

```markdown
![Capteur HTTP PRTG](images/05-capteur-http.png)
```

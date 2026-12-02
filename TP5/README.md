# TP5 – Administration Unix : configuration réseau sous RHEL 9

Compte rendu du TP 5 d'administration Unix, réalisé sur **Red Hat Enterprise Linux 9** (machine virtuelle VMware).
Le TP porte sur la configuration réseau en ligne de commande : les commandes `ip`, l'outil **NetworkManager** (`nmcli`, `nmtui`), puis les fichiers de configuration, le nom d'hôte et la résolution de noms locale.

> **Auteur :** Alaa Berguigua
> **Module :** Administration Unix
> **Rapport complet :** [`TP5_administration_unix_Alaa_Berguigua.docx`](./TP5_administration_unix_Alaa_Berguigua.docx)

---

## Sommaire

- [Environnement](#environnement)
- [Atelier 1 – Configuration réseau avec la commande `ip`](#atelier-1--configuration-réseau-avec-la-commande-ip)
- [Atelier 2 – Gestion des connexions avec NetworkManager](#atelier-2--gestion-des-connexions-avec-networkmanager)
- [Atelier 3 – Fichiers de configuration, nom d'hôte et `/etc/hosts`](#atelier-3--fichiers-de-configuration-nom-dhôte-et-etchosts)
- [Remarques](#remarques)
- [Compétences acquises](#compétences-acquises)
- [Structure du dépôt](#structure-du-dépôt)

---

## Environnement

| Élément | Détail |
|---|---|
| Système | Red Hat Enterprise Linux 9.8 (VM VMware) |
| Interface réseau | `ens192` |
| Réseau (DHCP) | `192.168.27.0/24`, passerelle `192.168.27.2` |
| Outils utilisés | `ip`, `nmcli`, `nmtui`, `hostnamectl`, `nano` |
| Accès | Compte root / `sudo` |

---

## Atelier 1 – Configuration réseau avec la commande `ip`

**Objectif :** consulter et modifier la configuration réseau avec `ip`. Ces changements sont **temporaires** : ils disparaissent au redémarrage ou au rechargement de la connexion.

| Commande | Rôle |
|---|---|
| `ip addr show` / `ip a` | Affiche les interfaces et leurs adresses (IP `192.168.27.130/24` sur `ens192`) |
| `sudo ip link set ens192 down` | Désactive l'interface |
| `sudo ip link set ens192 up` | Réactive l'interface |
| `sudo ip addr add 192.168.1.200/24 dev ens192` | Ajoute une seconde adresse IP à l'interface |
| `ip route show` | Affiche la table de routage |
| `sudo ip route add / replace / del default via …` | Ajoute, remplace ou supprime la route par défaut |

**Captures :**

![Affichage des adresses](./captures/atelier1-01.png)
![Interface désactivée](./captures/atelier1-02.png)
![Interface réactivée](./captures/atelier1-03.png)
![Ajout d'une adresse IP](./captures/atelier1-04.png)
![Gestion des routes](./captures/atelier1-05.png)
![Table de routage](./captures/atelier1-06.png)

---

## Atelier 2 – Gestion des connexions avec NetworkManager

**Objectif :** créer et gérer des profils de connexion persistants avec `nmcli` et `nmtui`.

| Commande | Rôle |
|---|---|
| `sudo nmtui` | Interface en mode texte de NetworkManager |
| `nmcli connection add type ethernet con-name "ens192-static" ifname ens192 ipv4.addresses 192.168.1.100/24 ipv4.gateway 192.168.1.1 ipv4.dns "8.8.8.8,1.1.1.1" ipv4.method manual` | Crée un profil à IP **statique** |
| `nmcli connection add type ethernet con-name "ens192-dhcp" ifname ens192 ipv4.method auto` | Crée un profil **DHCP** |
| `nmcli connection show` | Liste les profils |
| `nmcli connection up / down <profil>` | Active / désactive un profil |
| `nmcli device status` | État des interfaces |
| `nmcli device disconnect / connect ens192` | Coupe / rétablit la connexion (test avec `ping -c 2 8.8.8.8`) |
| `nmcli connection modify ens192 ipv4.method manual ipv4.addresses … ipv4.gateway … ipv4.dns …` | Modifie un profil existant |
| `nmcli connection modify ens192 ipv4.method auto` | Repasse le profil en DHCP |
| `nmcli networking off` / `on` | Coupe puis relance toute la connectivité réseau |

**Captures :**

![nmtui](./captures/atelier2-01.png)
![Création des profils static et dhcp](./captures/atelier2-02.png)
![Activation du profil statique](./captures/atelier2-03.png)
![Retour au profil DHCP](./captures/atelier2-04.png)
![Désactivation et réactivation d'un profil](./captures/atelier2-05.png)
![Suppression de la route par défaut](./captures/atelier2-06.png)
![Interface déconnectée : ping impossible](./captures/atelier2-07.png)
![Interface reconnectée : ping réussi](./captures/atelier2-08.png)
![Profils existants](./captures/atelier2-09.png)
![Modification en IP statique](./captures/atelier2-10.png)
![Redémarrage de la connexion](./captures/atelier2-11.png)
![Retour en DHCP et relance du réseau](./captures/atelier2-12.png)

---

## Atelier 3 – Fichiers de configuration, nom d'hôte et `/etc/hosts`

**Objectif :** revenir à une configuration propre, inspecter les fichiers de configuration réseau, puis modifier le nom d'hôte et la résolution de noms locale.

**Étapes :**

1. Retirer la passerelle et l'adresse statique du profil, puis relancer le réseau : l'interface retrouve son adresse DHCP (`192.168.27.130`).

   ```bash
   sudo nmcli connection modify ens192 ipv4.gateway ""
   sudo nmcli connection modify ens192 -ipv4.addresses 192.168.1.100/24
   sudo nmcli networking off && sudo nmcli networking on
   ```

2. Consulter le DNS : `cat /etc/resolv.conf` (fichier généré par NetworkManager).
3. Inspecter les profils enregistrés : `/etc/NetworkManager/system-connections/*.nmconnection`.
4. Changer le nom d'hôte **temporairement** : `sudo hostname rhel9-temp`, puis `systemctl restart systemd-hostnamed`.
5. Le changer **durablement** : `sudo hostnamectl set-hostname rhel9-badr`, puis `hostnamectl status`.
6. Ajouter une entrée dans `/etc/hosts` : `192.168.1.200 serveur-test.local`, puis tester avec `ping -c 3 serveur-test.local`.

**Captures :**

![Retour à la configuration DHCP](./captures/atelier3-01.png)
![resolv.conf](./captures/atelier3-02.png)
![Fichiers de connexion NetworkManager](./captures/atelier3-03.png)
![Nom d'hôte temporaire](./captures/atelier3-04.png)
![hostnamectl](./captures/atelier3-05.png)
![Entrée dans /etc/hosts et ping](./captures/atelier3-06.png)
![Contenu de /etc/hosts](./captures/atelier3-07.png)

---

## Remarques

- **Config temporaire ou persistante.** Les commandes `ip` agissent sur le système en cours d'exécution seulement, tandis que `nmcli` / `nmtui` écrivent des profils persistants dans `/etc/NetworkManager/system-connections/`.
- **Résolution via `/etc/hosts`.** Le nom `serveur-test.local` est bien résolu en `192.168.1.200`, mais le ping échoue (100 % de perte) car aucune machine ne répond à cette adresse dans le réseau du TP. La résolution de nom fonctionne donc, c'est la joignabilité qui manque.
- **Nom d'hôte.** `hostname` ne change le nom que jusqu'au redémarrage ; `hostnamectl set-hostname` le rend permanent.

## Compétences acquises

- Consulter et modifier la configuration réseau avec `ip` (adresses, interfaces, routes).
- Créer, modifier et basculer des profils IP statique / DHCP avec `nmcli` et `nmtui`.
- Distinguer configuration temporaire et persistante.
- Gérer le nom d'hôte (`hostname`, `hostnamectl`) et la résolution locale (`/etc/hosts`, `/etc/resolv.conf`).

## Structure du dépôt

```
.
├── README.md
├── TP5_administration_unix_Alaa_Berguigua.docx   # compte rendu complet
└── captures/                                     # captures d'écran des 3 ateliers
    ├── atelier1-01.png … atelier1-06.png
    ├── atelier2-01.png … atelier2-12.png
    └── atelier3-01.png … atelier3-07.png
```

# TP4 – Administration Unix : DNF et dépôt local (ateliers 2 et 3)

Compte rendu des ateliers 2 et 3 du TP 4 d'administration Unix, réalisé sur **Red Hat Enterprise Linux 9** (machine virtuelle).
Les ateliers portent sur la gestion des paquets avec le gestionnaire **DNF**, puis la création d'un **dépôt local** servi par Apache.

> **Auteur :** Alaa Berguigua
> **Module :** Administration Unix
> **Rapport complet :** [`TP4_administration_unix_Alaa_Berguigua.docx`](./TP4_administration_unix_Alaa_Berguigua.docx)

---

## Sommaire

- [Environnement](#environnement)
- [Atelier 2 – Gestion des paquets avec DNF](#atelier-2--gestion-des-paquets-avec-dnf)
- [Atelier 3 – Création d'un dépôt local](#atelier-3--création-dun-dépôt-local)
- [Difficultés rencontrées](#difficultés-rencontrées)
- [Compétences acquises](#compétences-acquises)
- [Structure du dépôt](#structure-du-dépôt)

---

## Environnement

| Élément | Détail |
|---|---|
| Système | Red Hat Enterprise Linux 9 (VM) |
| Gestionnaires de paquets | `dnf` |
| Serveur web | Apache HTTP Server (`httpd` 2.4) |
| Outils utilisés | `systemctl`, `createrepo_c`, `gedit` |
| Accès | Compte utilisateur + root |

---

## Atelier 2 – Gestion des paquets avec DNF

**Objectif :** installer, mettre à jour et gérer les paquets et groupes de paquets avec `dnf`.

| Commande | Rôle |
|---|---|
| `dnf install wireshark` | Installe Wireshark avec ses dépendances |
| `dnf check-update` | Liste les mises à jour disponibles |
| `dnf upgrade` | Met à jour le système (annulé volontairement : 393 paquets, 710 Mo) |
| `dnf history list` / `dnf history info 1` | Affiche l'historique et le détail des transactions |
| `dnf group list` | Liste les groupes de paquets disponibles et installés |
| `dnf group install "system tools"` | Installe un groupe de paquets |
| `dnf repolist` | Liste les dépôts activés |

**Captures :**

![Installation de wireshark](./captures/atelier2-01.jpeg)
![Mises à jour disponibles](./captures/atelier2-02.jpeg)
![dnf upgrade](./captures/atelier2-03.jpeg)
![Historique dnf](./captures/atelier2-04.jpeg)
![Groupes de paquets](./captures/atelier2-05.jpeg)
![Installation du groupe System Tools](./captures/atelier2-07.jpeg)
![Dépôts activés](./captures/atelier2-08.jpeg)

<details>
<summary>Toutes les captures de l'atelier 2</summary>

![](./captures/atelier2-06.jpeg)

</details>

---

## Atelier 3 – Création d'un dépôt local

**Objectif :** mettre en place un dépôt de paquets local, le déclarer dans DNF, puis s'en servir comme seule source d'installation.

**Étapes :**

1. Installer et démarrer Apache : `dnf install httpd`, puis `systemctl enable --now httpd` et `systemctl status httpd`.
2. Créer le répertoire du dépôt : `mkdir -p /var/www/html/mon_depot`.
3. Télécharger le paquet `wireshark` (`.rpm`) dans ce répertoire avec DNF.
4. Générer les métadonnées du dépôt avec `createrepo` (paquet `createrepo_c`).
5. Déclarer le dépôt dans `/etc/yum.repos.d/mon_depot.repo` :

   ```ini
   [mon_depot]
   name=Mon Depot Local
   baseurl=file:///var/www/html/mon_depot
   gpgcheck=0
   enabled=1
   ```

6. Désactiver les dépôts officiels :

   ```bash
   dnf config-manager --set-disabled rhel-9-for-x86_64-baseos-rpms
   dnf config-manager --set-disabled rhel-9-for-x86_64-appstream-rpms
   dnf repolist --all
   ```

7. Vérifier que l'installation fonctionne depuis le dépôt local : `dnf install wireshark` (le paquet est bien reconnu via « Mon Depot Local »).

**Captures :**

![Installation de httpd](./captures/atelier3-02.jpeg)
![Service httpd actif](./captures/atelier3-03.jpeg)
![Création du répertoire du dépôt](./captures/atelier3-05.jpeg)
![Paquet wireshark dans le dépôt](./captures/atelier3-06.jpeg)
![Installation de createrepo](./captures/atelier3-07.jpeg)
![Fichier mon_depot.repo](./captures/atelier3-08.jpeg)
![Test avec le dépôt local](./captures/atelier3-09.jpeg)

<details>
<summary>Toutes les captures de l'atelier 3</summary>

![](./captures/atelier3-01.jpeg)
![](./captures/atelier3-04.jpeg)

</details>

---

## Difficultés rencontrées

- **Erreurs de frappe (atelier 2).** `dnf group instzll` n'est pas une sous-commande valide ; DNF liste alors les sous-commandes possibles (`summary`, `list`, `info`, `remove`, `install`, `upgrade`, `mark`).
- **Commande absente (atelier 3).** `createrepo` n'était pas installé ; RHEL propose de l'installer via le paquet `createrepo_c`.

## Compétences acquises

- Utiliser `dnf` pour installer, mettre à jour, consulter l'historique et gérer les groupes de paquets.
- Gérer un service avec `systemctl` (démarrage, activation au boot, statut).
- Créer et configurer un dépôt local (`createrepo`, fichier `.repo`) et activer/désactiver des dépôts.

## Structure du dépôt

```
.
├── README.md
├── TP4_administration_unix_Alaa_Berguigua.docx   # compte rendu (ateliers 2 et 3)
└── captures/                                           # captures d'écran des ateliers 2 et 3
    ├── atelier2-01.jpeg … atelier2-08.jpeg
    └── atelier3-01.jpeg … atelier3-09.jpeg
```

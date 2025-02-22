
# Projet Ansible

**Auteurs :** Touhami BOUGHRARA / Djibril FALL / Khanison KHEEREESANTIKUL


## Description

Ce projet permet de déployer automatiquement deux environnements  :
un environnement de production et un environnement de staging, avec des configurations différenciées.

## Structure du Projet

```plaintext
projet-ansible/
├── ansible.cfg
├── clean.yml
├── group_vars
│   └── all
│       ├── vars.yml        # Variables globales
│       └── vault.yml       # Variables sensibles (cryptées)
├── host_vars
│   ├── 192.168.44.129      # Variables Production
│   │   └── vars.yml
│   └── 192.168.44.131      # Variables Staging
│       └── vars.yml
├── inventories
│   ├── production
│   │   └── hosts
│   └── staging
│       └── hosts
├── Makefile
├── playbook.yml
├── README.MD
├── roles
│   ├── app
│   │   ├── tasks
│   │   │   └── main.yml
│   │   └── templates
│   ├── mysql
│   │   ├── tasks
│   │   │   └── main.yml
│   │   └── templates
│   │       └── my.cnf.j2
│   ├── nginx
│   │   ├── handlers
│   │   │   └── main.yml
│   │   ├── tasks
│   │   │   └── main.yml
│   │   └── templates
│   │       └── nginx.conf.j2
│   ├── php
│   │   ├── dafaults
│   │   │   └── main.yml
│   │   ├── handlers
│   │   │   └── main.yml
│   │   ├── tasks
│   │   │   └── main.yml
│   │   └── templates
│   │       ├── php.ini.j2
│   │       └── www.conf.j2
│   └── sudo
│       └── tasks
│           └── main.yml
└── site.yml
```

## Environnements

Les adresses IP sont à adapter en fonction de chacun.

| Type       | IP              |
|------------|-----------------|
| Production | 192.168.44.129  |
| Staging    | 192.168.44.131  |

## Différences entre les environnements

| Paramètre        | Production       | Staging         |
|------------------|------------------|-----------------|
| PHP Memory Limit | 256M             | 512M            |
| Display Errors   | Off              | On              |
| Base de données  | myapp_production | myapp_staging   |

## Commandes disponibles

### Déploiement complet

Mot de passe du vault : `titi`

```bash
ansible-playbook playbook.yml --ask-vault-pass
```

### Déploiement par composant

**Tags disponibles :**

- sudo
- nginx
- php
- mysql
- app

```bash
ansible-playbook playbook.yml --ask-vault-pass --tags "tag1,tag2"
```

### Déploiement par environnement

**Production :**

```bash
ansible-playbook -i inventories/production/hosts playbook.yml --ask-vault-pass
```

**Staging :**

```bash
ansible-playbook -i inventories/staging/hosts playbook.yml --ask-vault-pass
```

### Nettoyage des serveurs

```bash
ansible-playbook clean.yml --ask-vault-pass
```

## Sécurité

- Les mots de passe et informations sensibles sont stockés dans un vault Ansible.
- Les accès à la base de données sont différenciés par environnement.
- Les configurations PHP sont adaptées à chaque environnement.

![Plateforme de messagerie d'entreprise](https://repository-images.githubusercontent.com/1159547074/61428cea-5139-4c35-8166-73ccdf1c07d3)

# Messagerie d'entreprise

Serveur de messagerie de la refonte Ouzbek Global : Postfix et Dovecot en DMZ, comptes virtuels stockés dans MariaDB côté serveurs, accès base par tunnel SSH, filtrage antispam et antivirus.

**Rapport en ligne :** https://sugira-yannick.github.io/Plateforme-de-Messagerie-Entreprise/

## Architecture

```text
Internet ──► OPNsense ──► DMZ  172.16.11.37   Postfix (SMTP) · Dovecot (IMAP)
                              │                SpamAssassin · ClamAV · Fail2ban
                              │  tunnel SSH, aucun port SQL ouvert depuis la DMZ
                              ▼
                         SRV  172.16.11.5     MariaDB, base mailserver
```

![Architecture](Images/ARCHITECTURE_RESEAU_SIMPLIFIE.png)

Le serveur exposé ne voit jamais la base en direct, et son compte SQL n'a de droits que sur la base `mailserver`.

## Briques

| Rôle | Outil | Réglage clé |
|---|---|---|
| Transport | Postfix | domaines, boîtes et alias lus dans MariaDB |
| Accès boîtes | Dovecot | authentification SQL, mots de passe hachés |
| Chiffrement | TLS 1.3 | SMTP et IMAP |
| Filtrage | SpamAssassin, ClamAV | contenu et pièces jointes |
| Protection | Fail2ban, nftables | bannissement des échecs d'authentification, politique drop |
| Contrôle | Lynis | 97/100 |

## Validation

| | |
|---|---|
| ![Tunnel SSH](Images/mail_07_tunnel_ssh.png) | ![Dovecot SQL](Images/mail_06_dovecot_sql.png) |
| Tunnel SSH vers MariaDB | Authentification Dovecot via SQL |
| ![nftables](Images/mail_08_nftables.png) | ![Lynis](Images/mail_13_lynis_audit.png) |
| Règles nftables | Audit Lynis |

## Contenu du dépôt

```text
index.html   rapport d'architecture et de sécurisation
Images/      captures de configuration et de validation
```

Fait partie de la [refonte du SI Ouzbek Global](https://github.com/Sugira-Yannick/REFONTE-ET-SECURISATION-DU-SYSTEME-D-INFORMATION). Base associée : [plateforme de base de données](https://github.com/Sugira-Yannick/Plateforme-de-Base-de-Donnees-Centralisee).

## Licence

Documentation sous licence [CC BY-NC-SA 4.0](LICENSE).

# sftp — Provisionnement d'un serveur SFTP sécurisé

Script Bash interactif qui installe OpenSSH et configure un serveur **SFTP chrooté** sur une machine Linux de la famille Debian/Ubuntu.

## Ce que fait le script

1. Met à jour les paquets et installe `openssh-server` / `openssh-client`.
2. Crée un utilisateur SFTP principal :
   - vérifie que le nom n'est pas vide et n'existe pas déjà ;
   - impose un mot de passe d'au moins **12 caractères** avec majuscule, minuscule et chiffre ;
   - shell `/usr/sbin/nologin` : aucun accès shell, uniquement SFTP.
3. Propose de créer des **utilisateurs supplémentaires**, rangés dans des sous-dossiers de l'utilisateur principal.
4. Ajoute au fichier `/etc/ssh/sshd_config` un bloc `Match Group sftpusers` :
   - `ChrootDirectory %h` : chaque utilisateur est enfermé dans son répertoire ;
   - `ForceCommand internal-sftp` : uniquement du transfert de fichiers ;
   - `AllowTcpForwarding no` : pas de tunnel SSH.
5. Redémarre le service `ssh` et s'arrête avec un code d'erreur si le redémarrage échoue.

## Prérequis

- Debian / Ubuntu (utilise `apt-get` et le service `ssh`)
- Un compte avec les droits `sudo`

## Utilisation

```bash
chmod +x sftp.sh
./sftp.sh
```

Test depuis un client :

```bash
sftp <utilisateur>@<ip-du-serveur>
```

## Arborescence créée

```
/sftp/
└── <utilisateur-principal>/        # racine du chroot
    └── <utilisateur-secondaire>/
```

## Limites connues et améliorations prévues

- Le bloc `Match` est ajouté à la fin de `sshd_config` à chaque exécution : relancer le script le duplique. Prévu : vérifier sa présence avant de l'ajouter et valider la configuration avec `sshd -t`.
- Authentification par mot de passe uniquement. Prévu : option clés SSH.
- Script interactif. Prévu : un mode non interactif (variables ou fichier) pour l'automatisation, puis un rôle Ansible.

## Licence

Voir le dépôt.

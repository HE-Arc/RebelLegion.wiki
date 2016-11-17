Voici la configuration utilisée pour l'envoi automatique de mail en cas de reset du mot de passe.

```ini
MAIL_DRIVER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=matbandeli@gmail.com
MAIL_PASSWORD=monmotdepassedapplication
MAIL_ENCRYPTION=tls
```

pour le mot de passe, j'ai demandé à google un mot de passe d'application (apparemment, cela est nécessaire
si on à une validation en 2 étapes sur son compte gmail)


Attention, un reboot du serveur est nécessaire car les informations du .env sont mis en cache au démarrage.

> Pour le déploiement, ce n'est pas nécessaire: https://webmail.srvz-webapp.he-arc.ch/
>
> _Yoan_

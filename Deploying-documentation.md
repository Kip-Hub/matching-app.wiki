Tot nu was mijn project alleen locaal te gebruiken, om hem online te krijgen gebruik ik de deployment services van _Heroku_. Aanvankelijk probeerde ik de Heroku CLI te downloaden, en installeren op windows, maar dit werkte niet. Vervolgens heb ik Heroku geinstalleerd met het volgende commando:

```
curl https://cli-assets.heroku.com/install.sh | sh
```
Daarna moest ik in de CLI inloggen op mijn Heroku account, met de volgende code:

```
$ sudo heroku login
```

Vervolgens heb ik een Git aangemaakt voor mijn project genaamd "matching-app-dk" om het project naartoe te pushen.

```
$ sudo heroku git:clone -a matching-app-dk
$ cd matching-app-dk
```

Tot slot heb ik mijn project bestanden gecommit, en gepushed naar de Heroku git
```
$ git add .
$ git commit -am "Heroku commit"
$ sudo git push heroku HEAD:master
```

En nadat ik mijn Environmental variables op Heroku heb toegevoegd, en in MongoDB alle IP's toegestaan heb, staat mijn project inmiddels online via de link:   
[Heroku link](matching-app-dk.herokuapp.com/ )

### Source

[Heroku - getting started ](https://dashboard.heroku.com/apps/matching-app-dk/deploy/heroku-git)

Bienvenue sur le wiki de l'application animationtrinantesmetropole .
# Démo

https://animation-tri-nantes.web.app

# Compilation

## Génération de apk (Android)

_(on fournit aux développeurs le keystore_ release_animationtrinantesmetropole2.keystore _et le mot-de-passe_ XXXXXXX _)_

- SET ANDROID_HOME=C:\dev\android-sdk
- SET JAVA_HOME=C:\dev\jdk1.8.0_66
- SET ZIPALIGNDIR=C:\dev\android-sdk\build-tools\28.0.3
- del /Q C:\dev\github-repositories\animationtrinantesmetropole\platforms\android\app\build\outputs\apk\debug\android-release-aligned.apk
- del /Q C:\dev\github-repositories\animationtrinantesmetropole\platforms\android\app\build\outputs\apk\release\app-release.apk
- cd C:\dev\github-repositories\animationtrinantesmetropole
- ionic cordova build --prod --release android

- cd %JAVA_HOME%
- jarsigner -sigalg SHA1withRSA -digestalg SHA1 -keystore C:\dev\github-repositories\release_animationtrinantesmetropole2.keystore -storepass _XXXXXXX_ -keypass _XXXXXXX_ C:\dev\github-repositories\animationtrinantesmetropole\platforms\android\app\build\outputs\apk\release\app-release-unsigned.apk mieuxvivreanantes

- cd %ZIPALIGNDIR%
- zipalign -v 4 C:\dev\github-repositories\animationtrinantesmetropole\platforms\android\app\build\outputs\apk\release\app-release-unsigned.apk C:\dev\github-repositories\animationtrinantesmetropole\platforms\android\app\build\outputs\apk\release\app-release.apk

## Déploiement sur Play Store

_(uniquement par les personnes habilitées)_

- Connexion au playstore 
_https://play.google.com/apps/publish/?dev_acc=16969586171229879628#AppListPlace_

- Choisir l'application
Menu "Gestion de la publication / Versions de l'application"

- Prendre le fichier _C:\dev\github-repositories\animationtrinantesmetropole\platforms\android\app\build\outputs\apk\release\android-release.apk_

# Branches

* La prod : master 
* La future version de 'Animation tri Nantes Métropole" : new_datas_for_version_2
* La future version de 'Mieux trier à Nantes" : pas encore définie.

# Projets

Pour l'instant on travaille sur la version "Appli pour Nantes Métropole" et plus tard on travaillera sur la version "Mieux trier à Nantes V3"

# Suivi des bugs et évolutions

4 niveaux : Faible, Moyen, Important et Bloquant.

Classés en _Bugs_ et _Améliorations_ (enhancement)

# Livrables

Les apks sont ici : https://drive.google.com/open?id=1skJQEtcafciXDRcS30U3ovOrOWsn98F2

Sur Google Play : 
* Animation tri Nantes Métropole 

# Pb compilation

npm install @ionic-native/core --save
npm install @ionic-native/geolocation --save
ionic plugin add corodva-plugin-geolocation

# compilation pour le web

ionic cordova platform add browser; ionic cordova build browser --prod

ionic cordova build --prod --release browser



## Génération de la version web

_Uniquement la 1ère fois : ionic cordova platform add browser; ionic cordova build browser --prod_

Les autres fois : 
* ionic cordova build --prod --release browser
* and copy all from the C:\dev\github-repositories\animationtrinantesmetropole\platforms\browser\www folder to your webserver

# Spécifications

Les images petites sont en 150*150 .

Les images grandes sont en 512*512 .

# Pipedream - Backoffice

* [Mieux trier à Nantes - Trisacs](https://pipedream.com/@chris-ren/mieux-trier-a-nantes-trisacs-p_pWCY6RW/)
* [Mieux trier à Nantes - Jours de collectes des déchets à Nantes](https://pipedream.com/@chris-ren/mieux-trier-a-nantes-jours-de-collectes-des-dechets-a-nantes-p_gYCQL6)
* [Mieux trier à Nantes - conteneurs](https://pipedream.com/@chris-ren/mieux-trier-a-nantes-conteneurs-p_pWCZae)
* [Mieux trier à Nantes - Recettes](https://pipedream.com/@chris-ren/mieux-trier-a-nantes-recettes-p_RRCnlP)
* [Mieux trier à Nantes - Actualités](https://pipedream.com/@chris-ren/mieux-trier-a-nantes-actualites-p_JZC2vx9)

* [Partagé (Cédric) : Annuaire CSV + Structure](https://pipedream.com/workflows?tab=shared)


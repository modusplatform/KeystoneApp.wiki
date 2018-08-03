## Actors



**Persons**
- [Keystone App Player](#keystone_app_player)
- [Keystone App Admin](#keystone_app_admin)
- [Keystone App Sponsor](#keystone_app_sponsor)
- [Keystone App Dev Person](#keystone_app_dev_person)

**Systems**
The following lists the systems that are used in the application. 
* [PA Historical Markers](#pa_historical_marker)
* [Application Datastore](#application_datastore) Firestore Database
* [oAuth Providers (Google, FaceBook, etc.)](#keystone_app_auth_provider)


<a name='keystone_app_player'></a>
##### KeystoneApp Player
The Keystone App player is someone who downloads the app and plays the game.


<a name='keystone_app_admin'></a>
##### KeystoneApp Admin
This actor maintains the data. They run scripts to update the historical marker datastore. They check the backups help with sys admin stuff.


<a name='keystone_app_sponsor'></a>
##### KeystoneApp Sponsor
This actor pays for advertising or rewards for the app player achievements.


<a name='keystone_app_dev_person'></a>
##### KeystoneApp Dev Person
This actor pays watches for support issues.


<a name='keystone_app_auth_provider'></a>
##### Third Party Authentication (oAuth)
This actor represents third party authentication.

<a name='application_datastore'></a>
##### Persistence/Datastore
This actor represents the database, Firestore.

<a name='pa_historical_markers'></a>
##### PA Historical Markers
This actor maintains a database of historical markers which are used to help educate a Keystone App player. This is primary source of markers in the game.
[https://data.pa.gov](https://data.pa.gov)
















#  Java EE Connectors: The Secret Weapon Reloaded

Het blijkt dat JCA connectors ook goed bruikbaar zijn voor andere
zaken dan voor MDB's. In het algemeen geldt dit zowel voor JEE6
als voor JEE 7. De verbetering in JEE 7 die het makkelijker maakt is
het opvragen van beans (CDI) en het feit dat de MessageListener
interface die niet meer verplicht geimplementeerd moet worden.
Daardoor kan een MDB meerdere soorten messages afhandelen, elk
met een eigen methode.

Tijdens de sessie gedemonstreerd met een JCA gebaseerde twitter client
die (met twitter4J) reageerde op twitter berichten.

## Voorbeelden
* [Sheldon - SSH client](https://tomitribe.io/projects/sheldon)
  * [Sheldon starter project](https://github.com/tomitribe/sheldon-starter-project)
* [Chatterbox - XMPP client met Google Chat](https://tomitribe.io/projects/chatterbox)
* Verschillende JEE7 gebaseerde starter projecten:
  * [Connector starter project](https://github.com/tomitribe/connector-starter-project)
  * [Connector starter project met security](https://github.com/tomitribe/connector-starter-project-with-security)
  * [Inbound connector starter project](https://github.com/tomitribe/connector-starter-project-inbound)
  * [Outbound connector starter project](https://github.com/tomitribe/connector-starter-project-outbound)

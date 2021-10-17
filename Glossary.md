Glossary of Common terms used in the solid environnement.

# Glossary
- solid specifications : https://github.com/solid/specifications 
- W3C : World Wide Web Consortium (elaborates recommendations and specifications)
- interoperability
- pod : 
- solid server [solid-server] 
- IDP : WebId Identity Provider
- LDP : Linked Data Provider
- CSS : Community Solid Server
- PSS : PHP Solid Server
- ESS : Enterprise Solid Server
- WAC : Web Access Control
- RDF : Resource Description Framework
- linked data 
- turtle, JsonLD : RDF languages used to describe linked data
- solidos (used to be mashlib) : web app used to display linked data (pod data's or external linked data)
- HTML : Hyper Text Markup Language
- WPS : Websocket Pub Sub (notifications)
- CRUD : Create, Read, Update, Delete (in solid used in conjonction with a RESTful API)
- SPARQL Query Language for RDF


# Solid environnement
## solid server and pod's
- a pod is a storage place linked to a webId : ex: https://solidos.solidcommunity.net/profile/card#me
- a pod can contain any type of data (linked data, text, music video, ....)
- pod's are stored on server. Solid servers should be interoperable. This means that a solid app should works on pod's from whatever server is used.

- a solid server is accessible through a url : https://solidcommunity.net
- a solid server can be an IDP (identity provider = provider of webId's), a LDP (linked data provider = pod provider) or both

- example of server
  - NSS : node-solid-server IDP+LDP open-source. solidcommunity.net is using NSS
  - CSS : community-solid-server IDP+LDP open-source
  - PSS : IDP+LDP open-source
  - ESS : enterprise-solid-server developped by inrupt
  - ...

## Linked data
Linked data are managed with the use of RDF libraries (rdflib.js, N3, ..)

## solid web app


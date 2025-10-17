Glossary of Common terms used in the solid environnement.
You can also see https://github.com/solid/vocab/tree/specification-terms

# Glossary
- ACL : Access Control List
- [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) : Create, Read, Update, Delete (in solid used in conjonction with a HTTP RESTful API)
- [CSS](https://github.com/solid/community-server) : Community Solid Server
- DPoP : [Demonstration of Proof-of-Possession](https://oauth.net/2/dpop/)
- [ESS](https://inrupt.com/products/enterprise-solid-server/) : Enterprise Solid Server
- HTML : Hyper Text Markup Language
- IdP : WebID Identity Provider (see also OIDC Provider)
- Interoperability
- LDP : Linked Data Provider
- [Linked Data](https://www.w3.org/standards/semanticweb/data)
- [NSS](https://github.com/solid/node-solid-server) : Node Solid Server
- OP : OIDC Provider
- [pod](https://github.com/solid/solidcommunity.net/wiki/Glossary#pod)
- [PSS](https://github.com/pdsinterop/php-solid-server) : PHP Solid Server
- [RDF](https://en.wikipedia.org/wiki/Resource_Description_Framework) : Resource Description Framework
- [solid-server](https://github.com/solid/solidcommunity.net/wiki/Glossary#solid-server)
- [solidos](https://github.com/solid/solidos) (used to be mashlib) : web app used to display linked data (pod data's or external linked data) implemented by default in NSS
- [solid protocol](https://solidproject.org/TR/protocol) : set of rules relative to solid server implementation and data interoperability
- [solid specifications](https://github.com/solid/specifications) : 
- [solid Technical report](https://solidproject.org/TR)
- SPARQL Query Language for RDF
- Store, kb ... : graph representation of linked data in computer memory
- turtle, JsonLD, [RDFa](https://en.wikipedia.org/wiki/RDFa) : RDF syntax notation used to describe linked data
- [W3C](https://en.wikipedia.org/wiki/World_Wide_Web_Consortium) : World Wide Web Consortium (elaborates recommendations and specifications)
- [WAC](https://www.w3.org/wiki/WebAccessControl) : Web Access Control
- [WebID](https://www.w3.org/wiki/WebID) : Web Identity
- WPS : [WebSocket](https://en.wikipedia.org/wiki/WebSocket) Pub/Sub (notifications)


# Solid environnement
## Solid and web 3.0
- Tim Berners Lee presentation at Oxford University 
https://www.w3.org/2023/Talks/0310-intro-solidos-tbl/intro-to-solidos.html#(1)
- [solid-architecture](https://www.w3.org/DesignIssues/diagrams/solid/2021-solid-architecture.svg)
- [solid project](https://solidproject.org/)
- https://www.inrupt.com/videos

## Introduction to solid-server behaviour
https://github.com/CommunitySolidServer/tutorials/blob/main/getting-started.md

### - pod
- a pod is a storage place linked to a WebID : ex: https://solidos.solidcommunity.net/profile/card#me
- a pod is a web server
- a pod can contain any type of data (linked data, text, music video, ....)
- pod's are stored on a Solid server.

### - solid-server
- a solid server is accessible through a url : example the community solid server https://solidcommunity.net
- a solid server can be an IdP (identity provider = provider of WebID's), a LDP (linked data provider = pod provider) or both
- Solid servers should be interoperable. This means that a solid app should works on pod's from whatever server is used.

- example of server
  - NSS : node-solid-server IdP+LDP open-source. solidcommunity.net is using NSS
  - CSS : community-solid-server IDP+LDP open-source
  - PSS : IDP+LDP open-source
  - ESS : enterprise-solid-server developped by inrupt
  - ...

## Solid web app
FOSDEM presentation by Noël de Martin https://fosdem.org/2023/schedule/event/sovcloud_from_zero_to_hero_with_solid/

### - Uses all standards of web 2.0

### - Solid pod resources
Are accessed via authenticated REST API following the [Solid protocol](https://solidproject.org/TR/protocol)

### - Linked data
Linked data are managed with the use of RDF libraries (rdflib.js, N3, ..)

## [SolidOS](https://github.com/solid/solidos)
- SolidOS is a default solid web app to access solid data on solid-server whose resources/container can be fetched on Unix like file-system
- NSS allways support SolidOS and CSS with file-system (example: CSS with mashlib recipe)

## Migrating centrally stored data to pods
https://forum.solidproject.org/t/migrating-centrally-stored-user-data-to-solid-pods/6423/8

## Pod Backup/Restore
You can zip/unzip a folder recursively and download/upload the zip file containing or not the .acl's
- https://bourgeoa.github.io/solid-filemanager as a zip/unzip with .acl's option
- https://otto-AA.github.io/solid-filemanager with no .acl's option 

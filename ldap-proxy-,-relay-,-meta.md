
## How To Install and Configure an LDAP Proxy-Cache Server

[The Proxy Cache Engine](https://www.openldap.org/doc/admin23/proxycache.html)

[How To Install and Configure an LDAP Proxy-Cache Server](https://memoriaferroviaria.rosana.unesp.br/pmf2/owncloud/core/doc/admin/configuration/ldap/ldap_proxy_cache_server_setup.html)

[Configuring LDAP Proxy Server with multiple AD/LDAP Servers](https://stackoverflow.com/questions/58432331/configuring-ldap-proxy-server-with-multiple-ad-ldap-servers)

[Control Directory Services with LDAP Proxy](https://www.itprotoday.com/compute-engines/control-directory-services-ldap-proxy)

Real detailed description of LDAP BAckend
[The LDAP backend (How do I setup/configure back-ldap?)](https://www.openldap.org/faq/data/cache/532.html)

## Configuring LDAP server

[Quick-Start Guide](https://www.openldap.org/doc/admin26/quickstart.html)

[ Configuring slapd](https://www.openldap.org/doc/admin26/slapdconf2.html)

[Configuring an LDAP Server](https://docs.oracle.com/cd/E37670_01/E41138/html/ch22s04s02.html)



## memberof

Статические группы: наложение memberof , много практической информации по memberof

[Статические группы: наложение memberof](https://webcache.googleusercontent.com/search?q=cache:obkiQ9ftxwwJ:https://pro-ldap.ru/books/diving/groups/static2.html+&cd=3&hl=ru&ct=clnk&gl=ua)
[Статические группы: наложение memberof](https://tylersguides.com/guides/openldap-memberof-overlay/)


OpenLDAP memberOf overlay
[OpenLDAP memberOf overlay](https://tylersguides.com/guides/openldap-memberof-overlay/#configuration_tag)


[man: slapo-memberof](https://www.openldap.org/software/man.cgi?query=slapo-memberof&sektion=5&apropos=0&manpath=OpenLDAP+2.4-Release)


## ldap filter examples

[C.2. LDAP Filters and Attributes for Users, Groups, and Containers](https://docs.oracle.com/cd/E23941_01/E26092/html/ldap-filters-attrs-users.html)

[How to write LDAP search filters](https://confluence.atlassian.com/kb/how-to-write-ldap-search-filters-792496933.html)

Ldap extending schema
[Extending schema](https://lists.fedorahosted.org/archives/list/freeipa-users@lists.fedorahosted.org/thread/4SMIUHQZNKBEJLR5GWEXGA5EMIMUBD5J/)


https://github.com/abbra/freeipa-userstatus-plugin is kind of canonical
example I made to demonstrate how to extend a schema, a CLI, and a web
UI, in addition to packaging this properly for an RPM-based
distribution. It is a fully-working plugin.


[A user status plugin example for freeIPA](https://github.com/abbra/freeipa-userstatus-plugin)

------------------------------
/usr/local/etc/openldap/slapd.conf


 cat  slapd.conf.tested
include		/usr/local/etc/openldap/schema/core.schema

## yar added
include         /usr/local/etc/openldap/schema/cosine.schema
include         /usr/local/etc/openldap/schema/nis.schema
include         /usr/local/etc/openldap/schema/inetorgperson.schema
include         /usr/local/etc/openldap/schema/openldap.schema

pidfile		/usr/local/var/run/slapd.pid
argsfile	/usr/local/var/run/slapd.args

# Load dynamic backend modules:

## yar added
moduleload	rwm
moduleload memberof.la

database config

#######################################################################
# META Database Definitions
#######################################################################

# Database
database meta
suffix "dc=proxy,dc=com"
rootdn "cn=manager,dc=proxy,dc=com"
rootpw secret

readonly        yes

# LDAP 1

uri "ldap://ipa1.core.idenon.com:389/dc=proxy,dc=com"

lastmod       off
suffixmassage   "dc=proxy,dc=com" "dc=core,dc=idenon,dc=com"
idassert-bind bindmethod=simple
   binddn="uid=admin,cn=users,cn=accounts,dc=core,dc=idenon,dc=com"
   credentials="supersecret1"
   mode=none
   flags=non-prescriptive
idassert-authzFrom "dn.exact:cn=manager,dc=proxy,dc=com"


#LDAP 2

uri "ldap://ipa02-dzento-v.dzento.com/dc=proxy,dc=com"
suffixmassage   "dc=proxy,dc=com" "dc=dzento,dc=com"
idassert-bind bindmethod=simple
   binddn="uid=y.sobolevsky,cn=users,cn=accounts,dc=dzento,dc=com"
   credentials="supersecret2"
   mode=none
   flags=non-prescriptive
idassert-authzFrom "dn.exact:cn=manager,dc=proxy,dc=com"

## yar added
overlay memberof




ldapsearch -h 127.0.0.1 -b dc=proxy,dc=com -D cn=manager,dc=proxy,dc=com -w \secret  uid=yaruser  * memberOf




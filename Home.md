Welcome to the freeipa-macosx-support wiki!
# Ideas
Rename to FreeIPA-darwin-support. macosx is not really current and the os had multiple names in the past years: NeXTStep, OpenStep, Rhapsody, Mac OS X Server, Mac OS X, OS X, macOS, iOS, tvOS, watchOS, etc. The only common denominator since the initial commercial release has been Darwin. Not to mention that it's the actual name for the Operating System and the commercial names listed above apply to Darwin distributions made by Apple and it's predecessors.
# Needed Items
In order to create the ODConfigTemplate, we need the following information from IPA:
* Kerberos realms: api.env.realm seems to do the job. What if there are multiple realms? Is it an Array?
* IPA Domain: api.env.domain
* IPA LDAP Servers: ?!?
* IPA LDAP read-write replicas: ?!?
* IPA LDAP read-only replicas: ?!?
* IPA LDAP Base DN: api.env.basedn
* IPA KADM Servers: ?!?
* IPA KDC Servers: ?!?
* Container for User Accounts: api.env.container_user
* Container for User Groups: api.env.container_group
* Container for Computer Accounts: api.env.container_hosts
* Container for Computer Groups: api.env.container_hostgroup
* Container for CA: ?!?
* Container for macOS Config: we will export an api.env.container_darwinODConfig (or something similar)
* Container for the Automount Map: ?!?
* Container for the Automount: ?!?
* Container for Machines (I don't exactly know what this is): ?!?
* ObjectClasses for User Accounts
* ObjectClasses for Groups
# Tasks that require some IPA expertise
* We also need to register in order watch for modifications to these properties and regenerate the ODConfigTemplate when something changes (new server, hostname changed, container change, etc.).
* We further need to depend on the activation of the Samba specific LDAP entries provided by IPA.
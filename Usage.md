The examples use reserved documentation addresses and names.

## Zones

A zone groups records and aliases, for example `home.arpa`. With **Do not forward unknown names**, names that do not exist in the zone are answered locally and never asked on the internet.

![Zones](images/zones.png)

## Records

**All records** shows the entries of all zones. **Create record** opens one dialog for a name with IPv4 and IPv6 addresses, aliases, MX and TXT. Select rows to edit or delete several at once. Hosts files and lists can be imported, everything can be exported as CSV.

With **Reverse lookup (PTR)**, the address also resolves back to the name. Enable it for one name per address.

![Records](images/records.png)

## Aliases

An alias is another name for an existing record. If the address of the target changes, the alias follows.

![Aliases](images/aliases.png)

## Addresses

The same records, sorted by address: which names point to an address, and is the reverse lookup unique? An address can be replaced everywhere in one step.

## Templates

Save frequently used addresses under a name, for example the one of a reverse proxy. They are offered as suggestions while typing.

## Blocklists

Block domains with your own entries or with lists from the internet, with exceptions and a daily update. A blocked name is answered as non-existent, with a null address or with an address of your choice.

![Blocklists](images/blocklists.png)

## Diagnostics and logs

**Diagnostics** contains the query test, statistics and the cache. **Logs** shows changes, logins and messages of the DNS service.

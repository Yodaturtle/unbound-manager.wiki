One DNS service is active at a time. Select it under **Settings → Connection**.

## Own resolver

A second container runs Unbound as a recursive resolver. It asks the responsible name servers directly and needs no public DNS provider. Alternatively, all queries or single domains can be forwarded to other servers, also with DNS over TLS.

Every configuration is checked with `unbound-checkconf` before Unbound loads it.

At first, the resolver answers only private networks. Add other networks under **Access lists**.

![Resolver options](images/resolver-options.png)

## OPNsense

The application manages the Unbound service of an existing firewall through its API. Changes are transferred in the background; **Overview** and the status of each entry show whether something is still pending. If the firewall is not reachable, changes wait in a queue.

## Switching

When you activate the other service, choose what happens to your zones, records and aliases:

- **Do not copy**
- **Add missing ones**
- **Replace existing ones** – deletes the entries in the target first

Forwarding, access lists and blocklists are not copied.

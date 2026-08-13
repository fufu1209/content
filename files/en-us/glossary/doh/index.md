---
title: DNS over HTTPS (DoH)
slug: Glossary/DNS_over_HTTPS
page-type: glossary-definition
sidebar: glossarysidebar
---

**DNS over HTTPS** (DoH) is a protocol for performing {{Glossary("DNS")}} resolution over an {{Glossary("HTTPS")}} connection, encrypting and authenticating DNS queries and responses.

With traditional DNS, queries are sent in plaintext over UDP (or TCP) on port 53, so anyone on the network path — for example, an {{Glossary("ISP")}} or a public Wi-Fi provider — can observe the {{Glossary("domain name", "domain names")}} being resolved, and can modify or block the responses. DoH protects the confidentiality and integrity of DNS traffic by sending queries to a DNS resolver over the standard HTTPS port (443), using the `application/dns-message` media type defined in [RFC 8484](https://datatracker.ietf.org/doc/html/rfc8484).

DoH is one of several encrypted DNS technologies; the {{Glossary("HTTPS_RR")}} DNS record is a related, complementary mechanism that can advertise a resolver's DoH endpoint.

## See also

- {{Glossary("DNS")}}
- {{Glossary("HTTPS")}}
- {{Glossary("HTTPS_RR")}}
- [DNS over HTTPS](https://en.wikipedia.org/wiki/DNS_over_HTTPS) on Wikipedia
- [RFC 8484: DNS Queries over HTTPS (DoH)](https://datatracker.ietf.org/doc/html/rfc8484)

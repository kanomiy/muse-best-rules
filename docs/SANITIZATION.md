# Sanitization checklist

This checklist is run in full before every release of this repository. Every box must pass; a single hit blocks the release.

- [ ] Search the full text for real personal names, aliases, family-member references, and identifying date combinations — no hits
- [ ] Search for place names finer than country level: districts, streets, buildings, stations — no hits
- [ ] Search for employers, clients, projects, and internal system names — no hits
- [ ] Search for anything shaped like an IP address, hostname, port number, or private network segment — no hits
- [ ] Search for real amounts: balances, holdings, quotas, prices actually paid — no hits (illustrative numbers must be labelled as examples)
- [ ] Search for account names, email addresses, order numbers, and similar identifiers — no hits
- [ ] Review every case example individually: the real event's time, parties, and outcome cannot be reconstructed from it
- [ ] Adopted rules are marked as adopted; third-party content is not included, only linked
- [ ] New material is classified (publishable / needs rewriting / never publish) before drafting; the never-publish class appears as category names only, with no content
- [ ] A reader who did not take part in drafting reads the whole release once, hunting specifically for combinations of harmless-looking details that could be cross-referenced

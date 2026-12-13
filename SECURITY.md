# Security policy

## Supported versions

Security fixes go into the latest release on `main`.

## Reporting a vulnerability

Please do not open a public issue for a security problem. Report it privately
through
[GitHub security advisories](https://github.com/teopaleface/Meal-Mapper/security/advisories/new).
Include the steps to reproduce, the affected version or commit and what an
attacker could do.

You should get a first reply within 7 days. Once a fix is released, the
advisory is published with credit to the reporter, unless you ask to stay
anonymous.

## Scope

Meal Mapper is designed to run on localhost. Especially relevant reports:

- a way to make Text2Cypher or the agent run a write or schema-changing query;
- a way to read the server-side API keys (model endpoint, ElevenLabs) from the
  browser;
- a bypass of the local account and session checks;
- answers that state facts not present in the retrieved graph.

The Docker demo account (`admin` / `admin`) is intentional and limited to the
localhost Docker stack. It is not a vulnerability unless it can be reached
from another machine with the default configuration.

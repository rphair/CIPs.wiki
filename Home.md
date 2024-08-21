Moved (2024-08-12) to: https://github.com/cardano-foundation/CIPs/wiki

Testing Mermaid (GitHub "flowchart" syntax) in the meantime (for forthcoming CIP repo PR "state diagram"):

```mermaid
flowchart TB
untagged[/new, untagged PR/]
-->|triage|Triaged
-->|discussed at CIP meeting|confirm{"assigned<br/>CIP number?"}
-->|no|Unconfirmed-->|"Github review,<br/>put on agenda again<br>when satisfactory"|confirm
confirm-->|yes|Confirmed
```
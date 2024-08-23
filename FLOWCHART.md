```mermaid
flowchart TB
untagged[/new, untagged PR/]
-->|triage|Triaged
-->|discussed at CIP meeting|confirm{"assigned<br/>CIP number?"}
-->|no|Unconfirmed-->|"Github review,<br/>put on agenda again<br>when satisfactory"|confirm
confirm-->|yes|Confirmed
-->|foo|Bar
%%-->|"passed peer &<br/>editor review"|"Last Check"
```
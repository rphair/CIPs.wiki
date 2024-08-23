```mermaid
flowchart TB
untagged[/new, untagged PR/]
-->|editors sanitise PR|triage(Triage)
-->|discussed at CIP meeting|confirm{"assigned<br/>CIP number?"}
-->|no|Unconfirmed-->|"Github review,<br/>put on agenda again<br>when satisfactory"|confirm
confirm-->|yes|Confirmed
-->|"passed peer & editor reviews"|lastcheck("Last Check")
```
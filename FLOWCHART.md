```mermaid
flowchart TB
untagged[/new, untagged PR/]
-->|editors sanitise PR|triage(Triage)
-->|discussed at CIP meeting|confirm{"assigned<br/>CIP number?"}
-->|no|Unconfirmed-->|"Github review,<br/>put on agenda again<br>when satisfactory"|confirm
confirm-->|yes|confirmed(Confirmed)
-->|"passed peer &<br/>editor reviews"|lastcheck("Last Check")
-->|"needs further<br/>discussion"|confirmed
lastcheck-->|"discuss at CIP meeting(s)<br/>until passing consensus"|merged[/merged PR/]
```
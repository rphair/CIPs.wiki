```mermaid
flowchart TB
untagged[/new, untagged PR/]
-->|editors sanitise PR|triage(Triage)
-->|discussed at CIP meeting|confirmTest{"assigned<br/>CIP number?"}
-->|no|unconfirmed(Unconfirmed)
-->|"Github review,<br/>put on agenda again<br>when satisfactory"|confirmTest
confirmTest-->|yes|confirmed(Confirmed)
-->|"passed peer &<br/>editor reviews"|lastcheck("Last Check")
-->|"needs further<br/>discussion?"|confirmed
lastcheck-->|"discuss at CIP meeting(s)<br/>until passing consensus"|merged[/merged PR/]
confirmed-->|no posted progress|waitAuthor("Waiting for Author")
-->|author commits &<br/>responds to reviews|confirmed
waitAuthor-->|"substantial period<br/>of no response"|abandoned("Likely Abandoned")
-->|author plans or<br/>schedules progress|waitAuthor
abandoned-->|"substantial period<br/>of no response"|closed[/closed PR/]
```
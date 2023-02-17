A quick way to understand how the Shuck Manager companion app works with the Shuck Ecosystem is through the provided flowchart:

```mermaid
graph TD;
    On-Create --> Start-Date/End-Date;
    On-Create --> Scan_button_toggle;
    Scan-button-toggle --> Stop-scanning : if-scanning;
    Scan-button-toggle --> Start-scanning : if-not-scanning;
```
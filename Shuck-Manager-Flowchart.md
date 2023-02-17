A quick way to understand how the Shuck Manager companion app works with the Shuck Ecosystem is through the provided flowchart:

```mermaid
graph TD;
    On-Create-->Start-Date/End-Date;
    On_Create-->Scan_button_toggle;
    Scan_button_toggle-->(if_scanning)_stop_scanning;
    Scan_button_toggle-->(if_not_scanning)_start_scanning;
```
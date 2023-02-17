A quick way to understand how the Shuck Manager companion app works with the Shuck Ecosystem is through the provided flowchart:

```mermaid
graph TD;
    On Create-->Start Date/End Date;
    On Create-->Scan button toggle;
    Scan button toggle-->(if scanning) stop scanning;
    Scan button toggle-->(if not scanning) start scanning;
```
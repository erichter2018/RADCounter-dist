## Fixes
- **Avoid spurious UIA fallback during MSAA idle backoff:** When Mosaic is open with no active study (or minimized), `MosaicMsaaReader` now preserves that idle reason across its 500 ms retry window instead of returning generic `"backoff"`, preventing unnecessary UIA tree walks (`Current Study` lookups).
- **Skip Mosaic scraping while awaiting first MT Pipe frame:** When the MosaicTools pipe is connected but hasn't sent its initial `study_data` payload yet, RADCounter now waits for the pipe instead of running (and discarding) a background MSAA/UIA scan.

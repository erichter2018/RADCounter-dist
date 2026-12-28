## Fixes
- Fixed **IP Stat %** missing studies during fast transitions and late Clario reads:
  - Transient Clario accession mismatches while CDP is connected now use a short per-accession cooldown (5 s) instead of a global 60 s backoff across all studies.
  - Studies waiting in the pending confirmation queue now pick up late-arriving Clario patient classes before saving (and merge onto already-saved `Unknown` records), and DB back-fills refresh **IP Stat %** immediately.
  - An open study's known patient class is no longer overwritten by a transient `Unknown` frame.
  - Normalized separator and lowercase Clario tokens (`STAT-IP`, `STAT/IP`, `ip`/`op`/`ed`/`er`) before combining Priority and Class.
- Clarified the **Mosaic Bridge** status-bar tooltip when connected to **MT Classic** (which does not include the bridge): now reads *"not reported by MosaicTools (expected off on MT Classic; only included in MT-BR)"* instead of *"waiting for status"*.

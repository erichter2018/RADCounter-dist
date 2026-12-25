## Fixes
- RADCounter now uses its own live Clario (InteleOrchestrator) CDP connection to read Priority and Patient Class when MosaicTools doesn't send a class or isn't connected, falling back to UIA only if CDP isn't available — and back-fills the study record if it already completed as `Unknown`. This fixes cases where **IP Stat %** stayed at `0.0%` when Edge/Chrome didn't expose UIA descendants.
- Prevented blank duplicate `Priority`/`Class`/`Accession` labels in InteleOrchestrator's DOM from overwriting populated values during CDP extraction.

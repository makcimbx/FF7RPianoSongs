# Piano note speed handoff

Static inspection of the PE-correlated Steam 1.005 and 1.004 Ghidra imports.
Exact executable identities and hook signatures are in `src/game/rva_catalog.json`.
This is not in-game validation or fresh authentication of the 1.004 file.

- Changing speed updates the selected 12-byte list row at `+8`; the first
  eight bytes of the row are the song name. See `PianoUiPresentationEvidence.md`.
- Confirm copies only the name to controller `+0xf30`, requests state 6 and
  reaches the same list Close call as Cancel. The mod restores stock backing
  at that close, losing the live speed edits and removing custom rows.
- Later, state 9 resolves the weak MusicList from controller `+0xe90` and
  calls `piano_note_speed_resolver` with the resolved widget in RCX and the
  confirmed name by value in RDX. The resolver reads only row pointer `+0x418`
  and count `+0x420` from the widget, compares both name DWORDs, and reads the
  matching row speed DWORD. A miss uses score metadata default speed, then
  native fallback. The list and row pointers are not retained.
- State 9 stores the resolver's EAX result as the chart's streaming frames
  (`+0x4c`), after score expansion. Native note rendering uses this window
  to position notes. It does not change chart time or audio tempo.

The mod carries the confirmed row's index across Close, keyed to the live
widget identity and the exact confirmed name, including the registered native
name for a custom song. The next state 5 exit authorizes one lookup. A later
state 5 exit invalidates an unused capture: native scenario modes can request
8 directly without confirming a song, and state 9 can skip the resolver when
its initial score metadata lookup fails. Reopening or destroying the
controller also invalidates the capture.

The exact state 9 call uses a one-row input for the native resolver, without
changing either game-owned list or native tuning.

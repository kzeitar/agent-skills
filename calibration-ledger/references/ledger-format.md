# Reading the Ledger Before New Work

Before starting non-trivial work in an area, check whether `CALIBRATION.md` (or the project's
established equivalent) has entries for the files or subsystem involved. If it does, read them
before writing code, not after something breaks.

The literal check to run: *what has this codebase been confidently wrong about here before, and
how was it found?* If the ledger has an answer, let it change what you verify before shipping —
that's the entire point of the record existing. An agent has no memory of last time; the ledger
is the substitute.

If the ledger has no entries for the area, that's not evidence the area is safe — it may just
mean nobody has built the record yet. Treat an empty ledger as "unknown," not as "clean."

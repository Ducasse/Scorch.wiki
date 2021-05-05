#Backlog

## Backend
Sista CogIt
- Compile unsafe byte code
- Counters
- Hotspots detection
- Register allocation

## Front
- gestion fallback
- deoptimisation
- optimisations

## Known bugs or glitches
- open the symbolic pane on exampleSafePeelUsedAfter decompiled takes ages. May be it does not loop. I stopped it before.

## Counters

- Counters are taken on every conditional branch
- Each counter is 32 bit long (no matter the platform)
- the 16 higher bits count the number of times execution arrived to the jump
- the 16 lower bits count the number of times the branch was NOT taken
- the number of times a branch was taken is then computed by substracting the two above.
- counters start with a maximum value (all ones) and decremented
- counters are allocated in the heap as a pinned array
- the method stores the address of the counter array (after the header)
- if a counter trips, we reuse the must be boolean trampoline
   - the must be boolean trampoline first checks for tripping, then checks for must be boolean if tripping is not taken
- there are three places where counters are taken:
  - normal conditional jumps
  - special conditional selectors (because they lookahead and inline conditionals)
  - forwarders inlined identical comparison
- the compiler assumes the bytecode structure of `and:` and `or:` and avoids inserting counters for them

- PICs seem to not have associated counters, only branches
- when accessing "PIC data", PIC classes and target methods are returned for PICs, and branches return their counts
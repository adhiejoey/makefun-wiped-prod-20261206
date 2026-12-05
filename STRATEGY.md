# Strategy — The Excuse You Blurt Out After Wiping Production

## Judge brief (from kit RULES.txt, criteria in order)

1. On-subject: a one-line excuse for deleting the production database.
2. Comic surprise: the laugh turns somewhere the reader could not see coming.
3. Sounds like something a developer would actually blurt out in the first
   second — a real voice, not a written gag.
4. Specific developer texture: migrations, backups, replicas, staging, the
   confirmation popup.
5. The joke is complete by the time the line ends, funny part inside the line.

## The line

> The popup asked if I was sure and I said yes — in my defence, the database never said it would take it personally.

114 characters, one line, no trailing newline in `entry.txt` (file length ==
line length, so the sealed scorer's 1–140 character gate reads exactly 114).

## WOW element (verified before finishing)

The twist is blame-shifting onto an impossible party: the developer does
not deny clicking "yes" — he accuses the *database* of taking it
personally, as if the DROP were a social slight and the database a wounded
ex. Nobody else in the field blames the victim's feelings; the usual field
is "I thought it was staging" / "the backup was in the DB" (both already
submitted by other entrants). The punchline lands in the last four words
("take it personally"), so the joke completes exactly as the line ends —
criterion 5 — and the whole line reads as a panicked first-second defence,
not a crafted gag — criterion 3. Dev texture is the confirmation popup
("Are you sure?") — criterion 4.

## Revision (v1 → v2)

- v1 (103 chars): "The database asked if I was sure, I clicked yes — honestly,
  at that point it felt like a team decision." Good voice, but the punchline
  ("team decision") is a generic deflection — it could excuse anything.
- v2 (114 chars): keeps the popup setup, replaces the generic deflection
  with a database-specific absurdity: the database "taking it personally".
  Sharper, more specific, and the surprise is bigger because the blamed
  party is the thing that was deleted.

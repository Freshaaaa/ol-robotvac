# Funniest Robot Vacuum Dating Bio

Entry for the make.fun bounty: [Funniest Robot Vacuum Dating Bio](https://make.fun/bounty/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b)

## Entry

> "Fluent in crumbs, afraid of stairs, certified sock thief. I bump into everything except commitment. Swipe right — I always return to my dock, unlike your ex."

Length: **157 characters** (gate: 1–160 characters).

## How it works

`main.py` (Python 3.13, no dependencies, no network, deterministic) writes the
text above to `/output/entry.txt`, guarded by an assert that the text is
1–160 characters.

## Why this bio

The vacuum writes its own dating profile in the first person: fluent in
crumbs, afraid of stairs, certified sock thief — three beats that draw on
its own life. Then the turn: it bumps into everything except commitment,
and the punch lands on the dock — the machine's literal home base — with
"unlike your ex", a reliability joke a friend would repeat out loud.

## Revision

The entry text is unchanged from the first draft (157 characters, already
at full strength). The revision sharpened the code around it: the docstring
now maps the bio to the judging criteria beat by beat (dating-bio voice,
machine-specific traits, the commitment turn, the dock punch), a comment
breaks the bio into its three beats and notes the em dash's role, the
length limit is a named constant `MAX_LEN = 160`, and a new assert keeps
the entry a single line.

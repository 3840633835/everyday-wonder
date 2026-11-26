# METHODOLOGY — Everyday Wonder

Competition: `u-pangg7-everyday-wonder-two-days-to-find-the-line-970432d3`
("Everyday Wonder, Two Days to Find the Line", $2, free entry).
Gate (kit `competition.yaml` / `RULES.txt`): the program writes one text to
`/output/entry.txt`; the sealed scorer requires UTF-8 text of 1–200
characters, not only white space. Only a valid entry goes before the judge.

Judge brief (in the kit, most important first):
1. Catches a small moment of wonder in everyday life in a single sentence.
2. Turns the moment at an angle the reader has not met before, so the
   phrasing itself is the surprise.
3. Lands its surprise in one read, staying a single clear sentence.
4. Grounds the surprise in something real and specific.
5. Keeps every word working, with no filler and no worn phrase.

## Competitor study

The leaderboard runs blind rounds, so no scores or ranks are visible and the
competition API withholds every entry's repository (`source_withheld` on all
2,850 submissions scanned). The public bounty page likewise shows no feed
entries in its text. Competitor READMEs were therefore found through GitHub
repository search (`everyday-wonder`, created after the 2026-11-24 opening)
and read — READMEs only, never code or entry files — for 8 public entries
(agay12/pangg7-wonder, Dimah28/everyday-wonder-20261124,
KazellaZenia/everyday-wonder-entry, hurulsufi12-art/everyday-wonder,
hatyibei/everyday-wonder, muhammadaldy198/everyday-wonder,
Idnafaa/everyday-wonder, alvenze/everyday-wonder, KuroriShizuri/
everyday-wonder-20261124, theo1603/makefun-everyday-wonder).

What the field does, and what the judge rewards: one concrete everyday
object plus one impossible-but-grounded turn — a handrail outrunning the
steps, a houseplant bending toward the router instead of the window, a
streetlight clicking on as you pass, a fridge falling silent at 3 a.m., a
photo strip whose third face smiles at something unseen, a neighbour's radio
playing a birthday song, a thermal receipt fading to blank. The strongest
lines keep one image, one turn, and an emotional undertow, with no filler.

Deliberately avoided: the brief's three examples (lift door / stranger's
song, pause before the kettle clicks, puddle holding the whole sky) and every
angle seen in the sampled competitors (escalator handrail, houseplant/router,
streetlight, fridge silence, photo strip, neighbour's radio/birthday song,
thermal receipt). No competitor line or code was copied; all candidates below
were written fresh in this session. A GitHub code search found no entry using
the lift-mirror / back-of-the-head angle.

## Candidates — 34 fresh sentences, scored /50

Scoring: small everyday moment /10, fresh angle (phrasing is the surprise)
/15, lands in one read /10, grounded and specific /10, every word working
/5. Character and byte counts were produced programmatically (Python
`len()` on the string and on its UTF-8 encoding); sentence counts by
splitting on `[.!?]+`.

| # | Score | Chars | Candidate |
|---|-------|-------|-----------|
| 1 | **48** | 97 | The lift mirror shows the back of my head, and for a second I meet the person everyone else sees. |
| 2 | 46 | 72 | The lift doors open on my own reflection wearing a coat I don't own yet. |
| 3 | 47 | 106 | The library book smells of someone else's summer, and suddenly I am homesick for a house I never lived in. |
| 4 | 46 | 84 | A raindrop on the bus window climbs back uphill to check on the ones it left behind. |
| 5 | 46 | 105 | The bus-stop bench is still warm where someone sat, and for a minute I am sitting inside their afternoon. |
| 6 | 44 | 110 | My neighbour's dog barks at my shadow before it barks at me, as if my shadow arrives home first every evening. |
| 7 | 45 | 120 | My key turns in the lock a half-second before I touch it, as if the door had been waiting longer than I have lived here. |
| 8 | 45 | 109 | The crosswalk button clicks under my thumb, and somewhere a city I will never meet changes its mind about me. |
| 9 | 39 | 73 | The last sip of coffee is always colder and somehow wiser than the first. |
| 10 | 44 | 95 | The microwave's last beep arrives a second late, as if the food needed a moment to say goodbye. |
| 11 | 42 | 115 | The neighbour's Wi-Fi is called FBI Surveillance Van, and every night my phone asks it for permission to come home. |
| 12 | 42 | 110 | My washing machine finishes its spin, and the silence afterwards sounds like the clothes holding their breath. |
| 13 | 45 | 78 | The ATM hands me my own money like a stranger returning a wallet I never lost. |
| 14 | 44 | 71 | My phone's autocorrect changed home to hope, and for once it was right. |
| 15 | 40 | 111 | The toast pops up before I remember putting bread in, and breakfast feels like a trick I performed in my sleep. |
| 16 | 44 | 81 | The bus timetable says seven minutes forever, then the bus arrives from the past. |
| 17 | 42 | 91 | The shower steam writes nothing on the mirror, and I miss the messages I never wrote there. |
| 18 | 42 | 98 | The vending machine drops two chocolate bars, and for a second the universe admits it owes me one. |
| 19 | 41 | 101 | The elevator counts my floors in a voice I almost recognise, and I wonder whose life it is narrating. |
| 20 | 43 | 102 | My shoelace unties itself the moment I think about running, as if my shoes had read the thought first. |
| 21 | 45 | 87 | The umbrella I forgot at the office is the only thing in my life that never forgets me. |
| 22 | 41 | 111 | The traffic light turns green the moment I stop believing it will, and I drive off feeling personally forgiven. |
| 23 | 46 | 97 | My reflection in the shop window walks half a step behind me, politely pretending not to know me. |
| 24 | 41 | 107 | The washing machine's last thump sounds like a heartbeat, and I realise the house has been alive all along. |
| 25 | 45 | 106 | The lift mirror catches me mid-yawn, and for a second I am looking at a stranger who is tired of being me. |
| 26 | 44 | 100 | The last sip of tea leaves a ring on the table, a small brown halo for a drink that is already gone. |
| 27 | 43 | 98 | My keys jingle a tune I almost recognise, as if they have been practising my walk home without me. |
| 28 | 42 | 76 | The rain on my windscreen spells nothing, but I slow down to read it anyway. |
| 29 | 43 | 121 | The lift dings on a floor nobody pressed, and the doors open onto an empty corridor that smells of someone else's dinner. |
| 30 | 42 | 90 | The street vendor's scale always rounds in my favour, as if the mangoes wanted to be mine. |
| 31 | 43 | 103 | The dust in the afternoon sun drifts upward for a second, and the whole room forgets which way is down. |
| 32 | 42 | 102 | My cat watches the blank television after I switch it off, as if the show had only just begun for her. |
| 33 | 39 | 93 | The moon follows my bus home and waits at my stop, like a neighbour who walks me to the door. |
| 34 | 46 | 110 | The lift mirror shows the back of my head, and suddenly I am meeting the person everyone else has always seen. |

Top of the table: #1 (48), #3 (47), #2 / #4 / #5 / #23 / #34 (46).

## Head-to-heads (judge criteria in order)

- **#1 vs #3:** both small moments; #1's angle (the back of your own head
  in the lift mirror) is one the reader has not met, while #3's vehicle
  (smell-memory) is a familiar device even though its turn ("homesick for
  a house I never lived in") is fresh. #1 wins.
- **#1 vs #2:** #2's future coat is vivid, but a reflection wearing
  something else is a known surreal trope; #1's identity jolt is rarer.
  #1 wins.
- **#1 vs #4:** #4's uphill raindrop is charming, but slightly cute and
  the uphill-rain image exists in poetry; #1's jolt is stronger and more
  adult. #1 wins.
- **#1 vs #5:** #5 ("sitting inside their afternoon") is quiet and lovely,
  but its surprise is gentler than #1's. #1 wins.
- **#1 vs #23:** both are reflection lines; a reflection lagging half a
  step behind is a more familiar trope than the back of one's own head.
  #1 wins.
- **#1 vs #34:** the same line; #1's "for a second I meet" is tighter
  than #34's "suddenly I am meeting … has always seen" ("always" dilutes
  the jolt, +13 characters for no gain). #1 wins.

## Refinement

The winner was tested against two variants: #25 (same lift-mirror setting,
"stranger who is tired of being me", 45/50 — the weariness turn is weaker
than the identity turn) and #34 (same line with "suddenly … has always
seen", 46/50). Neither clearly improves #1, so the winner stands
unchanged:

> The lift mirror shows the back of my head, and for a second I meet the person everyone else sees.

97 characters, 97 bytes, exactly one sentence (counted programmatically).
Why it wins: a lift mirror is real and specific; seeing the back of your
own head is an angle no reader has met (you never see yourself that way);
"the person everyone else sees" lands the surprise in a single read — an
identity jolt, not a decoration — and every word works (97 characters,
well inside the 200-character gate, which also helps the tie-break: fewer
bytes place first on an exact tie).

## Determinism

`main.py` holds the sentence as a constant and writes it verbatim.
`test_determinism.sh` runs it twice into separate directories and checks
byte-identity plus the gate; it passes (see the script).

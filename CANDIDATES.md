# Candidates — Sofa Fluff Denial

Brief (kit competition.yaml + RULES.txt): one original family-friendly
1024x1024 square picture, golden retriever sitting proudly amid exploded
sofa cushion fluff, pretending it never touched the cushion. Program
(main.py) writes /output/entry.png; gate PNG/JPEG, exactly 1024x1024,
<=1 MiB. Judge slices in order: (1) on-subject proud denial in exploded
fluff, (2) comedic clarity at a glance, (3) expressive charm,
(4) editorial cartoon storytelling, (5) visual craft. Joke + expression
over polish. Text in image allowed.

Skills: ai-image-prompting (brief first, 5-layer prompt: subject+context+
style+composition/lighting+technical, specificity, negative constraints,
variations then iterate one variable, compose for final square, real type
added in post if generated text fails) + illustrator (concept before
rendering, 5-8 colour palette, focal point readable <2s, single iconic
subject, spot simplicity at thumbnail size). Both SKILL.md read fully;
methodology only, no scripts run. Security check: no dangerous/credential
instructions in either.

Distinct from Dec 15 deny-retriever-sofa ("THE CUSHION STARTED IT.",
oath paw, teal/coral PIL cartoon): new punchline, new palette/staging,
AI-rendered editorial cartoon finished in code.

## Concepts gated by slice (5=carries slice, 1=fights it)
A. "I HAVE NEVER SEEN THIS SOFA." — dog enthroned centre-frame in the
   crater of a burst mustard sofa cushion, chest out, chin high, one paw
   pressed to chest in wounded innocence, fluff beard + fluff in mouth
   corner, side-eye at viewer. Speech bubble top.
   S1 5, S2 5 (absurd denial while sitting on it), S3 5, S4 5, S5 4.
B. Fluff halo angel — serene closed eyes, halo of puffs, no text.
   S1 5, S2 4, S3 4, S4 4, S5 5. Quieter joke.
C. "NOT MY FLUFF." — dog pointing paw away at fluff pile, looking away.
   S1 4 (pointing splits focus), S2 5, S3 4, S4 4, S5 4.
D. Press-conference podium. S1 3 (sofa demoted), reject.
E. Mugshot placard. S1 2 (no sofa scene), reject.

Winner direction A, generate variations, inspect each, iterate one
variable (expression/text) on the best.

## Generated variations — viewed and gated (internal assessment)
1. A "I HAVE NEVER SEEN THIS SOFA." — dog enthroned ON the teal sofa
   inside the burst mustard cushion, paw raised, side-eye, fluff beard
   + mouth tuft, text exact. S1 5 S2 5 S3 5 S4 5 S5 5. WINNER.
2. B/C "NOT MY FLUFF." — huge text, fluff crown, smug closed-eye face,
   but dog sits on the floor, cushion reads as a dog bed; sofa intact
   behind. S1 4 S2 5 S3 5 S4 4 S5 5. Rejected: criterion 1 staging.
3. C "IT EXPLODED ON ITS OWN." — fluff moustache/eyebrows very funny,
   dog on torn emerald sofa, but expression is surprised, not proud
   denial. S1 5 S2 4 S3 4 S4 5 S5 5. Rejected: expression slice.
Finish: winner quantized to 256 colours, 1024x1024 PNG, 508,160 bytes
(<1 MiB), viewed again after quantization — text/expression unchanged.
Embedded base64 in main.py; program validates PNG signature, IHDR
dimensions, IEND trailer and size before writing /output/entry.png.

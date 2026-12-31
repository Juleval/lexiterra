# Lexiterra: standalone version

A static web app: four files, no server code, no account, no tracking.

## Files

- `index.html`: the whole game, encrypted with the family passphrase (AES-256, key derived with PBKDF2)
- `version.txt`: build stamp; the app compares it each time it comes back to the foreground and reloads itself when a newer build is online
- `sw.js`: offline support (the game keeps working without network after the first visit)
- `manifest.webmanifest`, `icon-180.png`, `icon-512.png`: home screen icon and full screen mode

## Hosting

Upload the content of this folder, as is, to any static HTTPS host
(GitHub Pages, Netlify, Cloudflare Pages, a personal web space). HTTPS is required for offline support.

## On the iPad

1. Open the hosted address in Safari.
2. Share button, then "Add to Home Screen".
3. Launch the game from the new icon: it opens full screen and works offline.

## Access protection

- The repository and the address stay public, but the game content is encrypted. Without the passphrase the page shows only a code prompt.
- The passphrase is asked once per device; a derived key is then kept in the browser storage of that device.
- The protection is as strong as the passphrase. Never commit the passphrase to the repository.
- To change the passphrase, the file must be rebuilt (ask for a new build).

## Good to know

- Progress and records are saved on the iPad only (browser storage of the home screen app).
  Deleting the icon or clearing Safari website data erases them.
- To update the game, replace `index.html` and `version.txt` on the host. The iPad reloads the new build the next time the app comes to the foreground (never in the middle of an expedition).
- The address is public: anyone who has it can play, but nobody can see your child's progress.
- The world, the creatures and their drawings are original. No third-party characters, logos or images are used.

## Sync between devices

The game can sync the child's progress between several iPads and iPhones that use the same family code.
The save is encrypted on the device (AES-256-GCM, key derived from the family code) before it is sent to a small relay
(Cloudflare Worker + KV, code in `lexiterra-sync/worker.js`). The relay only stores the encrypted blob.
The relay address (https://lexiterra-sync.juleval.workers.dev) is built into index.html; it can be changed per device in the adult settings (Synchronisation).

## v0.3 and v0.4 (22/11/2026)

- History and geography (Archipel du Temps, Île des Horizons), CM2 preparation zones, Gribouillard (11 badges).
- English (Île de Brume): words, sentences, verbs, speaking bonus.
- Maths statistics for subtraction, division and complements to 10, 100 and 1,000.
- To update: replace index.html and version.txt only. Progress is kept.

## v0.5 (22/11/2026)

- Final sprint in every battle: 4 timed calculations; coins depend on speed and on the creature's stage.
- Shop: berries, shield, experience candy, accessories for the creatures.
- Natural English voice (Deepgram Aura-2 through Cloudflare Workers AI), with the iPad voice as fallback.

## Natural English voice: update the relay (once, about 10 minutes)

The game asks the relay for `/tts?v=<speaker>&t=<text>` and plays the MP3. Each text is generated once,
then served from Cloudflare's cache and kept on the iPad. Without the steps below, the game simply keeps the iPad voice.

1. Cloudflare dashboard > Workers & Pages > `lexiterra-sync` > Edit code: replace the code with `lexiterra-sync/worker.js`, then Deploy.
2. Same worker > Settings > Bindings > Add > Workers AI. Variable name: `AI`. Save (the KV binding `SAVES` stays as it is).
3. Check: open `https://lexiterra-sync.juleval.workers.dev/tts?v=asteria&t=Hello%20Edgar` in a browser. You should hear the voice.
   "Workers AI binding "AI" is missing" means step 2 is not done.

Cost: Aura-2 is billed $0.03 per 1,000 characters, counted against the Workers AI daily free allocation.
The 178 words and the sentences of the game are a few thousand characters in total, so a few cents at most.
The relay refuses texts longer than 200 characters and more than 600 new generations per day.

## v0.6 (25/11/2026)

- Île des Priorités (Maths): order of operations and brackets. 4 zones (no brackets, brackets, long calculations
  and placing brackets, word problems) and an arena (Badge Parenthèse). New creature type Parenthèse
  (Parenthon, Crochetor, Accoladon). Each correction shows the calculation step by step.
- Maths statistics: a "Priorités de calcul" table, one line per kind of calculation.
- Events calendar (adult settings > Calendrier des événements): a festival with a start date, a duration
  (24 h, 48 h, 3 days, 1 week) and the zones it covers. During the festival, the child plays "festival tours"
  that mix questions from those zones only. Options: coins ×2, "festival only" (other expeditions, the
  tournament and the tower wait until the end), goal in tours (medal + 30 coins). Events are synced.
- Times are those of the device that shows them: an event created at 18:00 in Singapore starts at 11:00 in Paris.

## v0.7 (27/11/2026)

- Coins have new uses. On every region page, a garden card at the bottom:
  - seeds: flower (4 coins, grows in 1 expedition), tree (10 coins, 3 expeditions), apple tree (15 coins,
    4 expeditions, then 1 berry per expedition on the island). 9 spots per island.
  - each completed expedition on the island (or a festival tour that covers it) waters its garden.
  - nature points of grown plants give a level: Île nue, Premières pousses, Prairie fleurie, Jardin, Bosquet,
    Île verte. Reaching Île verte gives 20 coins once. Grown plants and buildings appear around the island on the map.
  - buildings in 3 paid stages: house (10 + 15 + 20 coins, needs level 1; once finished, 1 coin per
    expedition on the island) and school (15 + 20 + 30 coins, needs level 2; +10 % experience per stage on the island).
- Île de la Sieste (bottom left of the map): the child puts a creature (not the companion) in a hammock.
  It gains 2 experience points per hour of real time, up to 10 hours (20 points), collected when it wakes up.
  A sleeping creature cannot be the companion or join the tournament team. Upgrades: second hammock
  (20 coins), third hammock (35 coins), soft cushions (40 coins, 3 points per hour).
- Gardens are synced (for each island, the richer garden wins). The nap island follows the latest save.

## v0.8 (27/11/2026)

- Boat, built part by part at the shipyard (home menu > Bateau). Each level has 3 parts paid separately:
  - Radeau (5 + 5 + 5 coins): Archipel du Temps and Île des Horizons.
  - Voilier (10 + 10 + 15 coins): Île de Brume and Île des Priorités.
  - Trois-mâts (15 + 20 + 25 coins): Île au Trésor (a chest with 4 to 8 coins, sometimes a berry, once a day,
    after the first expedition of the day), and each express crossing gives 1 coin.
- The continent, Numéria and Île de l'Écho stay reachable with the ferry. The Île de la Sieste is always open.
- No lost access: an island where the child has already played stays open, and an island covered by a current
  festival is open too. Adult settings > "Bateau à construire pour les îles lointaines" switches the rule off.
- The boat is synced (the most advanced one wins).

## v0.9 (28/11/2026)

Clearer maths progress charts for parents (📊 Maths de ...):

- **Daily success** replaces the daily error rate, on a fixed 0 / 50 / 100 % axis. The number of questions is shown under each day; days with fewer than 20 questions are drawn as hollow dots. A dashed line shows the overall average, which is the figure in the header, weighted by questions.
- **Success by family of exercises**: one small chart per family (tables and quick facts, calculation and numbers, measures and geometry, problems, order of operations). Recorded per day from this version on; earlier days only appear in the overall chart.
- **Green facts over time**: under the times-table grid, a curve of how many facts of the 0 to 9 block are green (never missed, under 4 s on average), for ×, +, − and ÷. It only rises when learning happens. Recorded from this version on, today's value is computed live.
- Data: `mdays[day].f[family] = {n, ok}` and `mdays[day].g = {x, +, -, /}`, synced with the existing per-day merge.

## v0.10 (28/11/2026)

Positive reinforcement for maths:

- **Fact colours follow the last 3 answers**, no longer the all-time error rate, so a fact missed long ago can come back to green. Green: no miss and no slow answer among the last 3, quick on recent answers (moving average), and 3 answers in a row if it was ever missed. Red: at least 2 misses among the last 3. New "↗ on the way" mark: missed before, right since. The same rule applies to the order-of-operations table.
- **Tamed calculations**: a fact that was missed and comes back to green is "tamed". The child sees a celebration banner with their creature and a chime, and the fact joins the "Calculs domptés" collection in the notebook.
- **Catch-ups**: a right answer just after a miss (facts and order of operations) shows "Erreur rattrapée" and is counted per day and in total.
- **Courage coins**: every 5 attempts at a calculation recently missed earn 1 coin, right or wrong.
- **Faster than at first**: the notebook lists the facts with the biggest speed gain (first 3 answers vs. recent moving average).
- **Weekly report**: every answer of the day counts as activity. On Monday the home screen offers last week's report: training days, questions, tamed facts, catch-ups. Medal by training days: bronze 2 days (5 coins), silver 4 (10), gold 6 (15). "Ma semaine" shows the current week and the medal collection.
- Parents' maths stats show tamed facts and catch-ups. All new data is synced (union for tamed facts and medals, max for counters, per-day max for activity).

## v0.11 (28/11/2026)

Island weather:

- Each island keeps its last 20 answers (`p.wx[land]`, a half-right answer counts as half an error). Weather appears from 10 answers: sun up to 20 % errors, clouds up to 35 %, rain up to 50 %, storm above 50 %.
- **Storm**: while the island where the boat is has a storm, every other island is out of reach (map shows ⛈️, region view explains why, treasure island and festival rounds wait). The current island stays fully playable, and the nap island stays open.
- The home screen shows the storm with an estimate of the right answers needed and a mission button: maths drill on Numéria and the Order of Operations island, word revision on the Word Continent, a region of the island elsewhere. Rain shows a gentle warning.
- When the storm lifts: rainbow banner and +2 coins. Crossing quizzes do not count; word revision counts for the Word Continent, maths drill for the current maths island.
- Adult setting "Météo des îles" turns it off; adults are never blocked.

## v0.12 (28/11/2026)

Family challenges (⚔️ Défis on the home menu):

- **Same questions for everyone**: a challenge stores its 10 questions when it is created, so every player answers exactly the same ones. One try per player; score first, time breaks ties.
- **Themes**: Calcul, Orthographe, Priorités, Anglais, Histoire-géo, Mélange (music is left out, its questions are not storable).
- **Challenge someone**: pick a theme, pick one or more family profiles (other children or the adult profile), the creator plays first. The challenged player sees "X te défie" on the home screen. Final ranking once everyone has played.
- **Daily challenge**: one per day, theme rotating through the week, created by the first family member who opens it; final at midnight.
- **Rewards**: +2 coins for each challenge played, +3 coins for the winner (claimed from the results screen, once). Answers still count in the player's statistics but not in the island weather.
- Results show the ranking, who is still to play, and the questions with answers once the challenge is final (or after playing the daily one).
- Stored in `S.defis`, synced across devices (union by id, first try kept, claims kept), kept 14 days.

## v0.13 (28/11/2026)

Île des évaluations (bottom of the map):

- Evaluations live in `lx/evals.js` (`EVALS`): title, subject, the lesson to learn (HTML) and the questions in the game format. They are written from photos of the lessons and shipped with a new build. One example is included ("Exemple : les tables de 7 et 8").
- **Adult settings > Île des évaluations > Gérer**: select the evaluation each child must pass, and the score to reach (70, 80 by default, 90 or 100 %). Results per child are shown there.
- **While the selected evaluation is not passed**, the child cannot enter any island, festival, challenge, tournament or the treasure island. The notebook, revisions, the nap island and the evaluation island stay open. The home screen shows the evaluation with "La leçon" and "Passer l'évaluation".
- **Below the score**: the result lists the missed questions with answers and explanations; the child must do a revision session on them (missed questions, repeated when few, padded to 5) before retrying, as often as needed.
- **Jewels**: emerald from the pass score, sapphire from 90 %, diamond at 100 %; a lower score never downgrades. "Mon coffre à bijoux" on the island shows the collection; past evaluations can be retaken to earn a better jewel.
- Evaluation answers count in statistics but not in the weather. Selection and threshold sync at family level (latest change wins), results per child.

## v0.13.1 (28/11/2026)

- New evaluation "La monarchie : François Ier, la Renaissance et Henri IV" (history, from the class notebook): lesson sheet with the four parts, dates and key words; 30 questions with an explanation each, 20 drawn at random per attempt (`pick`).
- Answer options of evaluation questions are shuffled on every attempt.

## v0.13.2 (28/11/2026)

- When selecting an evaluation for a child, the adult chooses **🔒 Bloquante** (must be passed before going on, as before) or **Sans blocage** (shown on the home screen with "Tu peux continuer à jouer", jewels as usual, nothing locked). The selected button shows the mode and removes the selection when tapped. Mode synced with the selection.

## v0.14 (28/11/2026)

Atelier des Plumes ✒️ (cursive handwriting with the Apple Pencil, bottom right of the map). Spec: `cursive-spec.md`.

- 26 lowercase letters of French school cursive plus 4 warm-up gestures, in 5 zones (warm-up, round letters, looped letters, bridge letters, last letters). Zone n+1 opens when every letter of zone n has reached 2 stars on its own.
- Each letter: watch (animated, start dot, arrows, stroke numbers), trace over the grey model ×3, write on my own ×2 at real notebook size (8 mm Seyès), then the model is overlaid and the child judges "Réussi" or "À refaire" (one extra try).
- Scoring (`lx/cursive_geo.js`, unit tests `tests/cursive.test.js`): start point, direction, stroke order, shape (DTW), coverage, precision, largest gap; on my own, the writing is deslanted, scaled and moved onto the model, so any slant and size are accepted. 0 to 3 stars with one positive tip.
- Left-handed mode (asked on the first visit, editable by the adult): tools on the right, model never under the hand, daily posture card, bar of t and crossing of x in any order and direction.
- Only the Pencil writes (adult setting "Écrire au doigt"); adult setting "Grandes lignes" doubles the size.
- Letter grid with state colours (last 3 attempts on my own), last ink of each letter, tamed letters, +1 coin per letter at 2 stars or more, activity counted in the weekly report. Synced (`curs` per letter, `ctamed`).

## v0.14.1 (28/11/2026)

- "Grandes lignes" is now on by default in the Atelier des Plumes (interline 4 mm, twice the notebook size), also on devices where it was saved as off. The adult can still turn it off to write at real notebook size.

## v0.14.2 (28/11/2026)

- Fix: "Quitter" did nothing during an evaluation, an evaluation revision or a family challenge (it tried to open a zone page that does not exist). It now goes back to the evaluation island, the challenges page, or the map for any other non-zone run.

## v0.15 (28/11/2026)

Atelier des Plumes, words:

- **Words** are built from the letter models: each letter is joined from the previous exit to its entry (high joins after b, o, v, w), with accents (é è à ù â ê î ô û, tréma), cedilla and dots, bars and accents as separate marks. Allowed: lowercase words of 2 to 10 letters (no capitals, apostrophes, hyphens or œ).
- New zones, open from the start: **Les liaisons** (bo, br, ve, vo, ou, os, wi, or, ol, oi) and **Mes mots** (4 words per session: the week's dictation list in `lx/cursive_words.js` first, then words he misspells in the game, then words of the Word Continent). Words: watch, trace once, write twice; +2 coins per word at 2 stars or more.
- Word scoring: the pen may be lifted inside a word; short strokes near a dot, bar or accent are matched to it, in any order; the rest is compared with the joined line (DTW, coverage, precision, largest gap). Missing marks: "N'oublie pas les points, les barres et les accents !".
- Letter models corrected: **c** (small loop at the top, as in the school model) and **q** (stem with a loop on the right, closing at the baseline). Arrows are spaced out on words.

## v0.15.1 (28/11/2026)

- Letters **c** and **q** redrawn after the Éducation nationale model: c starts at the top right with no entry stroke and no loop, turns left and stops just after the baseline; q makes the round, goes back up and comes straight down on the same line to two interlines below the baseline, then the pen is lifted.
- In words, the pen is lifted before c and q and after q, as taught in class; word scoring compares all the pieces of the line.

## v0.16 (28/11/2026)

Curfew and adult lock (Réglages adulte > 🌙 Couvre-feu):

- **Stop the game now** from the adult profile: until tomorrow morning (end time of the schedule, 7:30 by default), for 1 hour, or until lifted. Children see a night screen ("C'est l'heure du couvre-feu", end time) on every screen, including the profile choice; a game in progress is stopped and its time counted. Only "Profil adulte" with the code works.
- **Daily schedule**: on/off with start and end times (overnight ranges allowed).
- **Other iPads**: the curfew is synced; each iPad checks the relay every 45 s, even during a game, and stops within about a minute (sync must be on).
- **Adult code asked again** after inactivity: 5 min by default, settable to 2, 5, 10, 15, 30 min or never. Reopening the app in adult mode after that delay also asks for the code.

Cursive letters checked one by one against the official tracing descriptions:
- Round letters **a, d, g, o** now start under the first interline at the top right and turn left (no entry stroke), like c and q.
- **n, m** start under the first interline with bridges; **v, w** start with a small bridge; **x** is two strokes ")" then "(" ; **p** goes down, back up on the same line, then ends with a bridge.
- In words the pen is lifted before a, c, d, g, o, q, x and after q. Word scoring: robust normalisation (percentile box, separate x/y scales), direction checked piece by piece, dots/bars/accents recognised by size.

## v0.17 (28/11/2026)

Words (`lx/words_more.js`, loaded between the shared word library and `data.js`):

- **Class dictation words**: 113 words recovered from the past dictation lists (Wayang Kulit, Mon voisin Totoro, masques du Mali, palais du Maroc, le conte et les griots, le Sphinx de Gizeh). The words missed in a corrected dictation (musicien, précis, derrière, devant, lampe, ensemble, pièce) come back three times as often.
- New zone **Sentier des Dictées** in the Vallée des Noms (before the arena): spoken dictation, missing letters and choice questions on these words. The Atelier des Plumes "Mes mots" zone uses them after the week's list and the misspelled words.
- **Every word list doubled**: nouns for gender 26 → 52, adjectives 29 → 58, verbs 53 → 103 (regular -er and -ir verbs, plus 8 irregular verbs with full tables: lire, écrire, mettre, courir, dormir, devoir, savoir, boire), plurals 44 → 88, invariable words 54 → 104, synonyms 15 → 30, antonyms 14 → 28, word families 16 → 32, prefixes and suffixes 15 → 30, adverbs in -ment 32 → 64, manner adverbs 16 → 32, feminine adjectives 40 → 80 (written feminines 18 → 36), animal adjectives 14 → 28, silent letters 36 → 72, -é / -ée / -té words 40 → 80, animals 14 → 28, pronoun sentences 12 → 24, leur / leurs 14 → 28, quel / qu'elle 12 → 24.
- Checked: 3 750 generated questions over the 25 word zones with no empty or broken answer; conjugations of the new verbs checked in all four tenses.

## v0.18 (28/11/2026)

English (`lx/en_more.js`, loaded right after `en_data.js`): every list tripled, CM1 level (A1).

- **Words 178 → 539**: more greetings, numbers to 1000 and ordinals, colours, classroom commands, family, animals (14 → 42), body, feelings, school subjects and objects, the 12 months and the 4 seasons, telling the time, weather, routines, food (18 → 48), kitchen, recipe verbs, home, town, hobbies and instruments, action verbs.
- **Three new themes**: Clothes (Clock Town island), Transport and Nature (Home Hill island). They show in the English stats grid.
- **Sentences to put in order 38 → 114**, **grammar gaps 42 → 132** (to be, have got, a / an, plurals with irregular ones, present simple -s / -es, in / on / at for time, wearing, like / don't like, can / can't, there is / are, prepositions incl. behind, in front of, between, possessives, bigger / faster), **negatives 6 → 20**.
- Words without a clear picture are asked from the French word. No new picture repeats an existing one, and no two words share the same French translation.
- Progress already made is kept (words are stored by name, sentences and grammar by position, new ones are added at the end).

## v0.18.1 (28/11/2026)

Atelier des Plumes: **how to hold the Pencil**.

- New page **✋ Bien tenir mon Pencil** (button on the atelier home, green until it has been read once), adapted to the writing hand, with three small drawings: the grip (thumb and index pinch, Pencil resting on the middle finger, about 3 cm from the tip for a left-hander, 2 cm for a right-hander), the iPad position (turned clockwise and placed left of the body for a left-hander, the mirror for a right-hander), and the hand under the writing line with a straight wrist (the hooked hand above the line is shown as the thing to avoid). Plus: the other hand holds the iPad, palm may rest on the screen, sitting posture, and sitting to the left of a right-handed neighbour.
- The reminder at the start of a session now shows for both hands (once a day) with a "Voir les conseils" link; "C'est compris !" or "Retour" goes back to the session where it was.

## v0.18.2 (28/11/2026)

**iPhone layout.** On a phone the question card was squeezed into the space left by the scene and the keyboard: its text overflowed above it (over the creatures) and the answer box covered the first keyboard row. Now, on screens up to 600 px wide or up to 520 px high, nothing is squeezed: the scene is compact (smaller creatures, banner and names), the question card takes its natural height, the big word line shrinks to fit the width, the answer box fills the card width, and the keyboard keys are a little smaller (44 px). On an iPhone in portrait the whole question and keyboard now fit on one screen; in landscape the page scrolls. The iPad layout is unchanged.

## v0.18.3 (28/11/2026)

**Plural of nouns in generated questions.** "Accorde l'adjectif", "Écris au pluriel" and "Quels sont le genre et le nombre ?" built the plural by adding an -s, which gave "des palaiss", "des maraiss". They now use the shared `nPl()` rule: nouns ending in -s, -x or -z do not change (palais, marais), -eau/-au/-eu take -x (château → châteaux), -al → -aux (canal → canaux) except bal, festival, carnaval…, the 7 nouns in -ou that take -x, and œil → yeux, ciel → cieux, travail → travaux. Checked over all generated questions: no doubled ending left.

## v0.19.0 (29/11/2026)

**Fun pack.**

- **Codex secrets**: every creature has a "💡 Le savais-tu ?" fact linked to the subject of its type (spelling trap, number, measure, note, date, place, English word), shown once caught and read aloud with 🔊. Creatures already caught show it at once.
- **6 legendary creatures**, one per subject (Grammaurore, Infinitor, Harmonyx, Pharaonis, Méridion, Royalbion). 10 correct answers in a row during an expedition or a festival tour of that subject bring one; 5 correct answers without a mistake catch it, the first mistake makes it fly away. At most one encounter per subject per day; a caught legendary never comes back. Gold halo and crown in the Codex.
- **Daily event**: each day one open island gives double XP on its expeditions, and a creature of the day hides in its tall grass (7 creatures, one per weekday). The island is the same on every device for a profile and stays the same all day. Hidden during a "festival only" event.
- **Velodrome** (new island on the map and menu button): choose a subject, then one of 5 stages up to "L'arrivée à Passy". Each correct answer = 1 km out of 12, a mistake = a 3 s puncture. Three rivals (Tadéo le Grimpeur, Rocco Sprint, Pépin des Cols) ride at a fixed speed; 1st place unlocks the next stage. Coins 5/3/1, records per subject and stage. Maths races use the weak and slow facts first, like the boat.
- **What's new page** (🆕), open from the map and from the profile picker, with no code. A red dot shows on each profile until it has been opened.
- **Fix**: the Brume creature shared its key with the Ombre one (Brumichon), so a pronoun capture could give an English creature. The Brume one is now Brumouille; saved Brumichon creatures, which all behaved as the Brume one, become Brumouille (nickname and XP kept).
- Progress already made is kept: new data is added inside each profile, nothing existing is rewritten.

## v0.19.1 (29/11/2026)

**More mental-calculation combinations: 199 → 634 facts.**

- Additions and multiplications: every pair from 0 to 12 (91 each, was 36).
- Subtractions: every "a − b" whose number taken away and result go from 0 to 12 (169, was 36).
- Divisions: divisors 1 to 12, quotients 0 to 12 (156, was 64).
- Complements: every complement to 100 (37 + … = 100), not only the tens, and the 50s for 1,000 (127, was 27).
- The keys are the same as the parents' grids (0 to 12), so the new facts show in the stats. The drill level still counts only the 108 base facts, so it does not drop.
- Very easy facts (× 0, × 1, + 0, − 0, ÷ 1, a − a, 0 ÷ n) come up four times less often.

## v0.20.0 (29/11/2026)

**Vintage 1985 mode.**

- Adult settings > "🕰️ Mode vintage 1985": start (date and time, or "Maintenant") and duration (24 h, 48 h, 3 days, 1 week), for every child; "Arrêter" ends it. Stored in each child profile, so it syncs like the festivals.
- During the window: exercise-book look (Seyès lines, purple ink, blackboard buttons, sepia map, red-pen corrections), a banner on the map page, and the island "École de 1985".
- Five rooms of 10 questions, only on what was in the cours moyen programme of 15 May 1985 and is no longer in today's CM1/CM2 programme: French (passive voice, propositions, relative/interrogative/indefinite pronouns, present conditional, imperative and subjunctive, croire/rendre/tenir/recevoir/vivre, recitation of La Fontaine and Hugo), maths (règle de trois, circle perimeter, disc area, cuboid volume with a formulary, ares/hectares/centiares, hectolitres/décalitres, translation and rotation), history-geography (dates and figures the game does not ask yet, climate zones, imports and exports), civics (1789 and 1948 declarations, Constitution, commune/canton/département/région, P.T.T., S.N.C.F., road safety), sciences and computing (astronomy, time zones, tides, energy, diodes and transistors, LOGO turtle programs).
- Rewards: a "bon point" per correct answer, an image every 10 bons points (24 images, "Mon album 1985", kept after the window), XP for the companion. Bons points do not give coins.
- Vintage answers are not counted in the maths statistics.

## v0.21.0 (29/11/2026)

**Sciences et technologie: the Île des Savants.**

- New island (history-geography rules: reached by boat, tier 1), 4 zones and an arena, leader Docteure Fiole, "Badge Fiole". Content from the CM1/CM2 column of the cycle 3 programme (2023 version) only: matter and energy (states and changes of state, materials, mixtures, masses, movement and point of view, forms of energy, light and shadows, Moon phases, single-loop circuits), living things (cell, organ, organism, classification by shared features, digestion, blood circulation, food and healthy habits, life cycles), technical objects (need, function, solution, constraint, evolution, representation, life cycle, programmable objects, algorithms), planet Earth (solar system, weather and climate, Earth activity, resources, natural risks and prevention, ecosystems). Puberty and human reproduction are left to school.
- 168 bank questions (multiple choice, sorting, ordering) and three generators: mass conversions, electric circuits drawn in SVG ("la lampe s'allume-t-elle ?"), a robot on a grid. Missed items come back first (`p.sci`).
- New type Éprouvette (🧪): 6 creatures in 2 lines and a 7th legendary, Atomix. Sciences added to the Velodrome subjects.
- The Badge Fiole does not count for the Gribouille Tower: the 9 and 11 badge thresholds use the other badges.
- Vintage 1985 room: questions now in today's CM programme removed (Moon phases, planets, volcanoes, earthquakes, closed circuit, heart, lungs, bones and muscles).

## v0.21.1 (29/11/2026)

**Fix: thousands of duplicate creatures.** A device still on an older version did not know the new species (Brumouille since v0.19.0, and the newer creatures): when merging the sync data it could not find them in its species list and added the same creature again at every sync. Now:
- loading or syncing a save keeps one creature per species (best XP, nickname and accessory kept; companion, team and nap slots remapped);
- the merge matches creatures by species first, so a species unknown to one side is never duplicated again.
Update every iPad and iPhone to this version: a device left on an old version keeps adding duplicates on its side (they are cleaned on the updated devices at each sync).

## v0.22.0 (29/11/2026)

**Enseignement moral et civique: the Île de la Cité.**

- New island (boat tier 1, open from the start, below the evaluation island on the map, which is now 1930 units high), 4 zones and an arena, leader Juge Équité, "Badge Cocarde". Content from the EMC programme of 13 June 2024, CM1 (civisme and incivilités, democracy and the class council, equality in dignity, tolerance, fraternity, solidarity, empathy, digital civility) and CM2 (citizenship and nationality, duties, symbols of the Republic, the European Union, freedoms and fundamental rights within the law, Charter for the Environment, discriminations including racism, antisemitism, xenophobia, sexism, homophobia and LGBTphobia, harassment and the 3018, laïcité, belief, opinion and knowledge).
- 110 bank questions, about one third of situations ("Que fais-tu si… ?" at school, in the street, online, with a short explanation), and 5 sorting questions (knowledge / opinion / belief, civil / incivil, right / duty, symbol or not, discrimination or not). Missed items come back first (`p.emc`). Zone ids q1 to q5 (c1 to c5 are the Numéria zones).
- New type Blason (🛡️): 6 creatures in 2 lines and an 8th legendary, Marianix. EMC added to the Velodrome subjects.
- The Badge Cocarde does not count for the Gribouille Tower, like the Badge Fiole.
- Vintage 1985 civics room: questions now in today's programme removed (1789 and 1948 declarations, motto, tolerance, voting age, Parliament, government, judges, Palais-Bourbon, Élysée).

## v0.23.0 (29/11/2026)

**Vegetable garden, animals, and weather in the gardens.**

- Garden growth follows the weather of the island (same weather as the island's land, when the weather option is on): sun = 1 step per expedition, clouds = half a step, rain = 1 step (it waters), storm = nothing grows. The garden card says which weather is slowing the plants down; steps are shown with halves (1,5/3).
- New edible plants: salad (4 🪙, 1 expedition), carrots (5 🪙, 2), wheat (6 🪙, 2); the apple tree is edible too.
- Animals (new part of the garden card), allowed once an edible plant has grown on the island: one place per grown edible plant, 6 at most. Hen (12 🪙, eats wheat or salad, +1 🫐), rabbit (10 🪙, carrots or salad, +1 🪙), goat (18 🪙, salad or apples, +2 🪙), cow (25 🪙, wheat, +3 XP for the companion). At each expedition on the island, each animal eats one grown edible plant it likes (the plant stays); a hungry animal brings nothing and shows 😟. Each animal adds 1 nature point; up to 4 animals show next to the island on the map. Stored in `p.eco[region].an`, kept by the sync merge.

## v0.24.0 (29/11/2026)

**Maths complements and CM2 conjugation.**

- New maths region **Comptoir de Numéria** (land Numéria, at the bottom right of the map, type Cristal), 4 zones and an arena, leader Professeur Virgule, "Badge Virgule" (not counted for the Gribouille Tower). All questions are generated (programme 2025): decimals (place of tenths, hundredths and thousandths, comparing with the 3,5 / 3,45 trap, decimal fractions, adding and subtracting, × 10 and × 100, a number between two others), proportionality (multiples, missing value in a proportionality table, "is it proportional?"), data and probabilities (bar chart: read, most, total; bag of coloured balls; impossible / possible / certain; number of outcomes), symmetry (symmetric point on a grid, number of axes of a figure, capital letters with a vertical axis). Missed kinds of questions come back first (`p.nmb`).
- Volcan des Verbes: two "Préparation CM2" zones open after the Badge Braise: passé simple (être, avoir, 1st and 2nd groups, aller, faire, dire, venir, pouvoir, voir, vouloir, prendre, partir; -ger and -cer spelling kept) and plus-que-parfait (auxiliary in the imperfect, agreement with être), plus "which tense?" questions.

## v0.24.1 (29/11/2026)

**Fix: the vintage mode could not be stopped.** Stopping the vintage window from the adult profile changed every child profile, but not their date; at the next sync, a child profile that had been played more recently on another device brought the old window back. The sync merge now keeps the latest version of the vintage window (set, changed or stopped), whatever profile is newer. The adult card also has a direct "⏹️ Arrêter le mode vintage" button while the window is programmed or running.

## v0.25.0 (29/11/2026)

**Stages 4 and 5: Champion and Grand Maître.**

- For the creatures at stage 3 of a 3-stage line (not the 2-stage lines, legendaries or creatures of the day). Stage 4 "Champion": 1 000 XP and the CM2 programme of the creature's subject done (the "Préparation CM2" zones of the subject when it has some: French via the Volcan des Verbes, history, geography; otherwise every badge of the subject: maths = Mines de Cristal, Forge d'Acier, Île des Priorités and Comptoir de Numéria; music, English, sciences, EMC = their badge). Stage 5 "Grand Maître": 3 000 XP and the 6e programme, locked until the 6e content exists (`SIXIEME=false`).
- Same creature drawn with wings, a coloured halo and a medal (golden halo and star for stage 5); name "<species> Champion" / "<species> Grand Maître"; the XP bar of the team page explains what is still needed. Pure prestige in fights.
- Hugs on the nap island: each napping Champion gives +1 XP per hour to every other napping creature (+2 for a Grand Maître); the nap page says it.
- Stored as species keys `<species>#4` and `<species>#5`; the sync merge and the duplicate cleaning treat all stages of a creature as the same one and keep the highest stage.
- Fix: the adult card "Mode vintage 1985" only looked at the first child profile; when the window was stored on another child (profile created on another device), the card said "Programmer" and offered no way to stop it. It now looks at every child profile (most recent window first), and "Arrêter" stops it for all.

## v0.25.1 (29/11/2026)

**Fix: silent letters.** Three pairs of the Grottes Muettes gave a family word in which the silent letter is not heard: sirop / siroter, loup / louveteau, tabac / tabatière. They are removed (69 pairs left). All remaining pairs were checked: the family word starts with the whole word (dent → dentiste), except banc → banquette, tronc → tronçon and paquet → empaqueter, where the letter is heard as "qu", "ç" or "t" and is kept on purpose.

## v0.25.2 (29/11/2026)

**Legendaries: clearer and fairer.** The streak used to count every answer of the run, including the sprint-final calculations and the berry pause, and a festival mixed several subjects in one streak, so the legendary seemed to appear at random. Now:
- only the questions of the subject count; sprint final and pause neither add nor reset; in a festival each subject has its own streak; subjects whose legendary is caught or already met today do not count;
- the step bar shows "✨ n/10" (then "✨ !" once triggered) and a toast says the legendary will come at the end of the step;
- the flight message says it comes back the next day (one encounter per subject per day), and the Codex page of each legendary explains how to meet it.

## v0.25.3 (29/11/2026)

**Mental calculation: questions chosen by colour of the parents' grid** (boat crossings, training, pauses, sprint finals, Velodrome, legendaries).
- Colours as in the grid: red (at least 2 errors in the last 3 answers), yellow with an error (1 error in the last 3), "en bonne voie" ↗ (missed before, right since, not fast yet), yellow slow (~), green, not seen yet.
- While red calculations remain: every other question is a red one (so at least 50 %), the others are yellow (any kind) or not seen yet, half and half.
- No red left: every other question is an "en bonne voie" one, the others yellow or not seen yet.
- Green ones only when nothing else is left. The same calculation never comes twice in a row; very easy facts (× 0, × 1…) stay rare among the ones not seen yet.
- Big calculations off the grid (2 to 4 digits, unlocked by the drill level): 15 % of the questions, half of them among the missed ones.

## v0.26.0 (29/11/2026)

**Île des Énigmes: escape games** (spec: lexiterra-enigmes-spec).
- New island on the map (bottom left) and an "Énigmes" button on the home screen. Open from the start.
- 6 scenarios (castle, pyramid, submarine, observatory, Passy-Express night train, Gribouille's lab). Each one opens after the previous one is won.
- An escape has 4 rooms (CM1) or 5 rooms (expert, CM2). Each room is one riddle drawn at random from 21 families: 8 maths problem families, 7 logic families, 6 French families. Every riddle gives a hidden digit, with its rule shown in the room (units digit, number of letters, or digit on the right card).
- Final padlock: an order clue engraved on the chest tells how to arrange the digits. After 2 wrong codes, the clue is highlighted.
- Hints: 3 per riddle, 5, 10 and 15 coins. Without enough coins the hint is free, but the room gives no star. The answer is never shown.
- Soft timer: never a loss. Under 8 min (CM1) or 10 min (expert), the treasure is 50 % bigger. Best time and stars kept per scenario.
- Rewards: chest treasure (coins, berries, XP for the companion); a padlock creature per scenario (it evolves on the first expert win); every 3rd win, a rare treasure (the Clé d'or accessory the first time, then gold coins); Badge Cadenas after 4 different scenarios, which opens the expert versions. The badge does not count for the Gribouille Tower.
- Leaving keeps the escape: "Reprendre" continues at the same room, same riddle, same time.
- Notebook: success rate per riddle family.
- Sync: wins and records merged from both devices (max wins and stars, best time); an older device keeps the escape data.

## v0.27.0 (29/11/2026)

**Île de la Lecture: books, comics, gods and the refuge** (spec: lexiterra-lecture-spec).
- New island at the bottom of the map (the map is 220 px taller) and a "Lecture" button on the home screen. Open from the start.
- 3 public-domain classics rewritten in CM1 French: Les Malheurs de Sophie (Facile, 6 chapters), Le Livre de la jungle (Moyen, 7 chapters), Le Tour du monde en 80 jours (Difficile, 8 chapters). Up to 6 glossary words per chapter, shown on tap.
- 2 comic series drawn in the game (SVG panels with speech bubbles): Les ruses de Renard (Roman de Renard, 4 episodes) and Fables en cases (La Fontaine, 4 fables).
- Reading guard: the "J'ai fini de lire" button works only after scrolling to the end and a minimum time (300 words a minute; 4 s a panel for comics). Font size A− / A+ (16 to 28 px), kept per child.
- Questions after each chapter: comprehension and inference MCQ, options shuffled. "Relire" opens the text; the question then gives 1 wisdom instead of 3. After a wrong answer, the passage that holds the answer is shown.
- A chapter is validated with at least half the answers right on the first try; otherwise the child rereads it (half the minimum time) and tries again. Stars: 3 for a perfect chapter, 2 for 75 %.
- Wisdom 🦉: 3 per right first answer (1 if reread), +5 per new chapter, +3 for the first 3 stars, +20 per book or series finished. Replaying a perfect chapter gives a third of the question wisdom.
- Gods: one per book (Malicette, Sylvarion, Chronaute), unlocked with a full-screen scene. In the Temple, each god gives +5 wisdom a day (up to 3 days kept; a clock moved back gives nothing). Badge Grimoire after the 3 gods, outside the Gribouille count.
- Refuge: 8 Petits Lettrés to adopt (30 wisdom, then +10 each). A finished comic series gives a free adoption ticket. Each creature learns 6 tricks (10 to 40 wisdom) through a timing mini-game; tapping it plays a trick. A favourite shows in the corner of the home screen. Gods and Petits Lettrés never join the team, the tournament or the wild encounters.
- Leaving keeps the reading: same scroll position, or same question with the same order of options.
- Notebook: reading card (chapters, first-try rates for comprehension and inference, wisdom, gods and pets). Codex: hints for the new creatures.
- Sync: chapters, finished books, gods, tickets and tricks merged from both devices; pets merged by species; the wisdom balance follows the newest profile, like the coins.

## v0.28.0 (29/11/2026)

**Active evaluations until 80 %** (spec: lexiterra-eval-active-spec).
- New third mode in the parents' evaluation settings: "Active jusqu'à 80 %", next to "Bloquante" and "Sans blocage" (both unchanged).
- The child must take the evaluation before his next round. Under the threshold, the results show the score per lesson part, the errors and a "Relire" button per weak part.
- Lesson parts: explicit `parts`, or the `<h3>` sections of the lesson (names from `pn`), or one part "Toute la leçon". Every question has a `pt`. Tables 7/8: 2 parts; Monarchie: 6 parts (François Ier, Renaissance, guerres de Religion, Henri IV, dates, mots).
- Round gate: expeditions, crossings, festival, défis, tournament, Gribouille, Tour de France, Plumes, Treasure tower, drill, Énigmes rooms, Lecture chapters and comics, training, hammock, shop. In review, the round starts with 2 or 3 questions (3 with 2+ weak parts) on the weak parts, missed questions first, no repeat of the previous sheet; then the requested round resumes by itself.
- Wrong review answer: the right answer, the explanation and the lesson passage of that part. A sheet without error gives 1 coin.
- A part is acquired with at least 3 of its last 5 review answers and the pass threshold reached. All parts acquired: the evaluation must be retaken before the next round; a failed retake starts a new cycle.
- Leaving an evaluation in progress: 10 minutes to restart it (banner with the time left), then the game is locked (only the evaluation, its lesson, the profile switch and the adult screens). A restart begins at question 1 with a new draw. The countdown uses the last answer time, so it survives a reload.

## v0.28.1 (29/11/2026)

- Fix: the badge counter on the home screen counted out of 16 (the regions only). It now counts out of 18, with the Cadenas (Énigmes) and Grimoire (Lecture) badges, like the badges page.

## v0.29.0 (29/11/2026)

**Énigmes: three real levels** (spec: lexiterra-enigmes-levels-spec).
- Levels: Normal (CM1, 4 rooms, 8 min), Difficile (end of CM1 / start of CM2, 5 rooms, 10 min; the former "Expert", same saves `e1x`), Expert (CM2, 5 rooms, 12 min, key `e1xx`). Expert opens when the escape is won in Difficile. Treasure 70 🪙, 20 🫐, 100 XP; the first Expert win adds 50 🪙 ("Trésor du maître") and a 👑 on the card. No creature at Expert.
- Maths recalibrated for the 3 levels (money, durations, sharing, perimeters and areas, fractions, proportionality, ages, multi-step problems): bigger numbers, 2 to 3 steps, division by 2-digit numbers, non-integer ratios, h/min/s, overnight durations, tiles, sums of fractions.
- 4 new families: conversions (pm9), useless data (pm10), timetables and price tables (pm11), percentages / scales / speeds (pm12, Expert only).
- French and logic unchanged in Normal and Difficile (checked against v0.28 on fixed seeds); new Expert versions: Fibonacci-like and doubling sequences, two-equation balances, 5-child grid, 4-digit codes from 0 to 9, magic squares with 2 hidden cells and no sum, calendars across two months, tables of 6/7/8/11/12/25 and primes, 3 to 5 letter shifts, 8-letter anagrams, acrostics without letter counts, and 25 new French items.
- Notebook: names of the 4 new families.

## v0.29.1 (01/12/2026)

- New evaluation "Fractions : un entier + une fraction" (`ma-fractions-entiers`, Maths, 30 questions, 15 drawn), from Edgar's CM1 worksheet: decompose (13/4 = 3 + 1/4), recompose (4 + 2/3 = 14/3), decimal fractions (257/100 = 2 + 57/100, 3 + 4/10 = 3,4). Lesson in 3 parts (`pn`), so the active mode reviews part by part. Stacked fractions in questions and lesson (class `fr`).

## v0.33.0 (07/12/2026)

- Two new books in the Library (Île de la Lecture), both retold for CM1 with a glossary and questions after each chapter (comprehension and inference):
  - `b4` "L'Île au trésor" (Robert Louis Stevenson, 1883), level Moyen, 7 chapters of about 600 words, 5 questions each. Its god is Trésorion, the golden pirate parrot.
  - `b5` "Vingt mille lieues sous les mers" (Jules Verne, 1870), level Difficile, 8 chapters of about 650 words, 6 questions each. Its god is Nautilia, the deep-sea nautilus lady.
- The island menu and the Temple now count books and gods from the data (5 books, 5 gods). The Badge Grimoire is still won with 3 gods awake.

## v0.32.0 (07/12/2026)

- New history evaluation `hist-louis14` "La monarchie absolue : Louis XIV, le Roi-Soleil": a lesson in 6 parts (a child king, an absolute king, Versailles and the court, wars and Protestants, dates, words) and 39 questions, 20 drawn at random. Listed right after the first monarchy evaluation.
- Asking again for an evaluation already passed: in the parents' Evaluations screen, a passed evaluation shows "Redemander" with the three modes (blocking, active until 80 %, not blocking). `evReask` archives the old result in `o.hist` (last 10), keeps the jewel, resets the score, the tries and the active-mode cycle, and raises the round number `o.rn`. Selecting an already passed evaluation always starts a new round. The child's card explains why it is back.
- Sync: the `ev` merge keeps the higher round `rn` first, then the most tries, so a new round is not overwritten by the other iPad.

## v0.31.0 (06/12/2026)

- Spelling rules: 22 rules in `ORULES`. 12 are new, each with its lesson and generator: adjectives in [eu] (-eux, except bleu; nouns in -eu), silent last letter of adjectives (found with the feminine), nouns in -eur (except beurre, heure, demeure), feminine nouns in -ie (except souris, brebis, perdrix, nuit, fourmi) and in -ue (except vertu, tribu), -oir or -oire, -il or -ille, jobs and fruit trees in -ier/-er, m before m b p, g ge gu, c or ç, s or ss. The other 10 reuse the existing zone generators and lessons (plurals, silent letter of nouns, -ée, feminine of adjectives, -ment, -er/-é/-ez, homophones, leur).
- Mixed into the calculations: during boat crossings and the companion's pause, 1 question in N is a spelling question (`S.drill.orth`, parents' setting: off, 1 in 4, 1 in 3 by default, 1 in 2; the counter runs across trips). Never for the adult profile, never in evaluations, family challenges or the sprint final. Spelling answers do not change the island weather.
- Adaptive choice (`orthPick`): rules to review (2 mistakes or more in the last 4 answers) weigh 7, rules in progress 3.5, the next 2 unseen rules 2.5, mastered rules 1.2 (0.4 if already seen today); never the same rule twice in a row. The first question of a rule shows the rule; every correction shows the reminder.
- Statistics per rule in `p.orth[id]` (`n`, `ok`, `l4`, date) and per day in `p.odays`, both merged by sync (`moreN`). New page "Orthographe" (notebook and parents): counts by state, daily success curve, rules by group with their lesson and last answers, 10-question adaptive training and 8-question training on one rule.

## v0.30.0 (05/12/2026)

- Garden: tap a plant to select it, then "Arracher" and confirm. The spot is freed so another plant can go there. No refund; the panel says how many nature points the island loses and warns when an animal would have nothing left to eat. Each removal increments `eco[id].rm`; the sync merge now keeps the copy with more removals (`ecoPick`), then the higher `ecoScore`, so a pulled plant does not come back from another iPad.
- Île des Énigmes: 8 new families, Difficile and Expert only (`ENI_MINLV` = 1): pm13 ages (sum and difference, parts), pm14 balances and hidden prices (substitution, two purchases), pm15 perimeters and areas (rectangle, L-shaped room), pm16 counting (outfits, menus, round-robin matches, two-digit numbers), lg8 who has what (grid logic, 3 or 4 children), lg9 race rankings (4 or 5 children, "juste après", "n'est pas premier"), fr7 charades, fr8 common word. Logic clues are generated until exactly one solution remains, then useless clues are dropped (`eniClues`).

## v0.33.1 (09/12/2026)

- New class dictation (Day of the Dead in Mexico): 32 words added to the Sentier des Dictées.
- The 11 words missed in the corrected dictation (célèbre, préparant, fête, joyeux, voyage, cimetière, décorer, colorés, mexicains, photos, papiers) come back more often, before the older missed words.

## v0.34.0 (09/12/2026)

- Evaluations: new question kind `{q, a, alts?, kw:1}`, a key word to write on the game keyboard instead of a multiple choice. 12 questions of "La monarchie : François Ier…" and 15 of "Louis XIV" are now key words (names, places, vocabulary).
- Matching (`kwCmp`): case and a leading article are ignored; a small typo (accents, hyphen, 1 letter, 2 for words over 7 letters) still counts as a right answer, unless the answer is closer to another key word of any evaluation (Sully / Lully). Only the exact spelling earns +1 bonus point.
- A recognised answer with a typo shows the right spelling before going on. Result page: words spelled right, bonus points, total out of (questions + key words), words to learn to spell.
- Bonus points give coins only above the best bonus so far (`ev[id].bb`, synced with the evaluation). The diamond needs 100 % and every key word spelled right. The small revisions before playing (active mode) accept typos the same way, with the reminder.

## v0.34.1 (09/12/2026)

- New class dictation "Le Machu Picchu (Pérou)" (rule é / è / e without accent): 39 words added to the Sentier des Dictées. No missed words yet.

## v0.35.0 (09/12/2026)

- New island on the map, Île de la Dictée (bottom right, `DWI`): the class dictation of the week, from `DICT_WEEK` (id, title, rule, lesson, words, `miss`, sentences with `[[word]]` gaps). To change the week, replace `DICT_WEEK`; its words also stay in `DICTW`, so they keep coming back on the Sentier des Dictées.
- Daily challenge: 10 week words (60 % dictated, 25 % right spelling to pick, 15 % gap), in this order: words missed in class (`miss`), words to review, new words, then a few learnt ones. First challenge of the day: +2 coins. Unlimited replays.
- Sentence dictation, open after challenges on 2 different days (always for the adult): 3 sentences, least used first; each gap is a question, the whole sentence is read aloud, earlier gaps shown, later ones hidden. First 100 %: +5 coins and the medal on the island.
- Word chips: learnt (3 right in a row), to review, on the way, not seen, from the shared word statistics. `CURS_WEEK` now takes the week words, so cursive starts with them.
- Progress in `p.dw[id]` (days, best score, medal), merged by sync (`dwPick`: union of days, best score). The two buttons are blocked by a blocking evaluation, like the other rounds.

## v0.36.0 (16/12/2026)

- New teacher discovery edition, built from the same source with `EDITION='teacher'` into `out/prof/` (address `…/lexiterra/prof/`), encrypted with its own code (`secrets/.pass_prof`). Own storage names (`lexiterra-prof-*`), own service worker cache and manifest ("Lexiterra Prof"), no sync. Spec: `docs/lexiterra-teacher-spec.md`.
- Espace enseignant: guided tour (10 steps on the real screens, resumable), the game with everything open on the "Découverte" profile (adult code 0000), programme catalogue (domain texts, live counts of zones, exercise types and words, an example, 5-question sample rounds), demo pupil Lina (seed 20261216: 40 zones, 70 words learnt, 20 to review, 6 red facts, 2 evaluations, dictation days, reading), opinion form (14 criteria, remarks, pilot, draft kept, outbox when offline).
- Relay: `POST /fb` (checked, 16 KB, 50 a day, kept 365 days), `GET /fb` and `DELETE /fb/<id>` with `Authorization: Bearer <FB_TOKEN>`.
- Family edition: adult settings, "Avis des enseignants": list, details, delete, CSV export (UTF-8 with BOM, `;`). The token comes from `secrets/FB_TOKEN` at build time.
- Family service worker: no longer deletes the teacher cache.

## v0.37.0 (16/12/2026)

- New pilot pupil edition, built with `EDITION='pilot'` into `out/eleve/` (address `…/lexiterra/eleve/`), own code (`secrets/.pass_pilot`), own storage names (`lexiterra-eleve-*`), own cache, sync on (its own slot, never the family one). Spec: `docs/lexiterra-pilot-spec.md`.
- Pilot adult settings, "Suivi par l'enseignante": follow-up code `SUIVI-XXXXX-XXXXX` (10 signs, 49.5 bits) for one pupil; from the code (HKDF) come the report slot, the instructions slot and the AES key. The report (the followed profile only) is pushed at opening and after rounds, at most every 2 minutes; instructions are read at opening, when the app comes back and every 10 minutes, applied once. "Couper le suivi" deletes both slots.
- Teacher edition, "Mes élèves suivis" (5 at most): follow-up page with the real data and the 4-week evolution, evaluation to set (mode à préparer, active, bloquante), dictation of the week (title, rule, 5 to 60 words, up to 10 sentences with `[[word]]`, preview), "Suivi coupé par la famille".
- Pilot side: "Évaluation proposée par ton enseignante", "Dictée de ton enseignante" (`S.dwc`, replaces `DICT_WEEK`; its words go to the Sentier and to cursive; the progress of the previous dictation is kept). The sentence dictation is hidden when the dictation has no sentences.
- Relay: `DELETE /s/<slot>`. Family and teacher service workers keep the pilot cache.


## v0.36.0-idea (13/12/2026, parallel branch, merged in v0.38.0)

- Idea Box (`Idées` button on the home screen, for every profile). A child picks a category (game idea, something to learn, bug, free idea), types up to 500 characters and/or draws with the Pencil or a finger (3 colours, 2 widths, eraser, undo, clear; once a Pencil has been used, finger touches are ignored on the pad). The drawing is stored as a 480 × 360 JPEG, 25 KB at most.
- Status set by the adult: Nouvelle, Acceptée, En cours, Réalisée, Pas retenue, with a dated history. The child sees only their own ideas and their status; a red dot on the home button shows a status that changed since the last visit, and the changed ideas are highlighted. A child can delete an idea only while it is still new.
- Adult: the `Idées (n)` button on the adult home and a card in the settings open the list of all children's ideas, with filters (to handle / all / each status, category, child) and sort by date. The adult can change the status or delete any idea.
- Data in `p.ideas[id]` (id, cat, text, img, st, hist, t, u, del) and `p.ideasSeen`. Sync with `ideaMerge`, record by record: the latest change (`u`) wins, a deletion is kept as a tombstone for 60 days. Limits per child: 100 ideas and 40 drawings, removing the oldest done or declined ones first, never the new, accepted or in-progress ones.

## v0.38.0 (16/12/2026)

- Merge of the two v0.36.0 branches: the Idea Box (built on 13/12 from v0.35.0 in another conversation) and the teacher edition (v0.36.0) plus the pilot pupil edition (v0.37.0). Three-way merge from v0.35.0; the three conflicts resolved by hand (render redirections, NEWS, end of the script). The Idea Box news entry becomes v0.38.0.
- Saves made with the Idea Box version keep their ideas (`p.ideas`) and progress; the Idea Box works in the three editions.

## v0.39.0 (17/12/2026)

- Rouage creatures (type `rouage`, word nature "mot de liaison"): Cliquet, Engrenor, Mécanox; Loupiot, Indicia, Sherlouve; Casse-Tête, Labyrinthe, Dédalion; Énigmus (legendary sphinx). Met only after an escape game won (`eniFinish` wrapper): Normal gives line A, Difficile line B, Expert any line not caught yet; sure at the first win of a level, then 1 chance in 2; Énigmus after a win at each of the 3 levels. Capture: 3 puzzles of the level, 2 right answers. Stage 3 needs an Expert win. Data `p.eniRg = {won:{lv:n}, pend}`, merged by maximum. Spec said 4 levels: the game has 3 (Normal, Difficile, Expert), so the Expert rule replaces the Difficile one.
- Geometry: new Numéria region `formes`, "Plateau des Formes" (Professeur Compas, Badge Compas, not counted for the Tour du Gribouille): zones g1 Galerie des Polygones, g2 Jardin des Cercles, g3 Grotte des Solides, g4 Tour des Angles, g5 Lac de la Symétrie, g6 Champs des Mesures, g7 Carte au Trésor, g8 arena. `geoFor` with 34 kinds (`nmbK` keys `gN:…`, stats in `p.nmb`, missed kinds come back), SVG figures. Answers by choices or typed numbers (no tap-on-figure or ordering format).
- Book b6 "Le Tour de la France par deux enfants" (G. Bruno, 1877, adapted): 12 chapters of about 440 words (shorter than the 650 planned, for a CM1 reading time of 3 minutes), 5 questions each, following the real order of the journey (Phalsbourg, the border, Épinal, Jura, Bourgogne and Le Creusot, Auvergne, Lyon and Saint-Étienne, Rhône valley and Marseille, Canal du Midi, Bordeaux and uncle Frantz, the shipwreck and the North, Paris and the Grand'Lande). Map of the journey on the book page (`tfMap`), god Hexagone.
- Teacher catalogue: Comptoir and Plateau des Formes added to Mathématiques.

## v0.39.1 (17/12/2026)

- Mental calculation (`drillQ`): the same calculations came back too often. A simulation with 3 red facts showed one calculation asked 9 times in 40 questions: the red facts bypassed the daily limit, only the last 2 questions were excluded, half the questions were always reds even with 1 or 2 of them, and the daily counter was lost at each reload.
- New rule: no calculation twice within 8 questions and 3 times a day at most, reds included (`DQ_GAP`, `DQ_DAY`, counted in `p.dq` so it survives a reload); share of focus questions = 10 % per focus calculation available, 50 % at most; when everything is used up, the least asked today comes back. Same simulation: 3 times at most per calculation, reds still worked first.

## v0.51.0 (31/12/2026)

- Report cards: a 2026 report for the parents (adult settings) and one for the child (Mon carnet), then one report every month with the progress since the previous one.
- Subjects, strengths, priorities with the zone to practise, reading, spelling, calculation, geometry, assessments, and a short appreciation computed from the figures. Print, PDF or copy as text for the parents.
- A subject with fewer than 20 questions gets no level.
- One more book in the reading advice.

## v0.50.0 (31/12/2026), the book chosen by the reader

- **New book, Les Légendes du Mont-Blanc:** an original story in 12 long chapters (about 10,000 words, literary French with a glossary) and 72 questions. Seven legends hide a puzzle that the reader can solve before the heroes.
- The geography and the history (the landslides of the Fiz, Donati's visit, the glaciers, the first ascent) follow real facts; the characters and the legends are invented or freely inspired by Savoyard folklore.
- **New guardian:** Cimeraude, a small wyvern, wakes up at the end of the book.
- **Reader's quiz:** when the chosen book is in the game, the quiz page opens it. The vote goes on for the next one.

## v0.49.0 (30/12/2026), the set square, the ruler and the reader's quiz

- **Geometry, 3 new zones** on the Plateau des Formes: positions on a grid, vocabulary and coding, perpendicular and parallel lines. They do not change the arena or the badge.
- **L'Établi:** drawing with the finger, with a set square and a ruler that move, turn and click into place. 10 exercises at 3 levels: shown, helped, alone. A refused drawing says which gesture is wrong.
- **Mini-assessment:** 12 points on the three lessons, with the corrections. The adult page shows the marks, the successes and the most frequent error.
- **Reader's quiz** (Lecture): 8 questions, a reader's profile, 3 real books to look for and, in the family edition, a vote for the next book of the game. The adult page shows the answers and copies the list of books.
- Fixed: missing icons on islands with more than four zones.

## v0.48.0 (30/12/2026), New Year

- **31 December, the 12 strokes of midnight:** 12 questions from all the open subjects, the zones the child finds hard first. Each question settled lights one hour of the clock and prepares a rocket. A wrong answer costs nothing: the question comes back at the end (twice at most). Leaving keeps the hours already lit.
- **1 January, the fireworks:** the 12 rockets, then 2027 in the sky, watched by the child's team. +25 coins once. The clock and the fireworks stay open until 10 January.
- **2026 album:** 5 pages with the child's own numbers, frozen on 31 December (or at the first opening in 2027). Open until 31 January.
- **Resolutions:** the child chooses 3 goals out of 9 for January and the game follows them. +30 coins for each goal kept, +2 trade tickets for the three.
- Family edition only. All of it follows the family sync.

## v0.47.1 (23/12/2026), the winter surprise

- **24 December:** a teaser on the home page, with one small calculation. Nothing opens before the 25th.
- **25 December to 3 January:** a tree with one gift a day. Each gift opens with a CM1 question; a wrong answer gives a hint and costs nothing. The gift of the 25th opens without a question.
- A missed gift stays under the tree until 10 January. After that the tree is put away.
- **Adult page:** a note for each child, shown inside the gift of the 25th.
- Family edition only. The gifts already opened and the note follow the family sync.

## v0.47.0 (22/12/2026), Edgar's ideas and the 50 legendaries

- **50 legendaries this year:** 25 species, each as a male ♂ and a female ♀.
  - 16 new species (two more per subject) arrive in 4 waves: 22/12/2026, 06/02/2027, 03/04/2027 and 01/06/2027. Before its date, a legendary shows as a silhouette with its date in the Codex.
  - Each legendary is unique in a family (all the children of the iPad and of the synced iPads). Ten right answers in a row bring a legendary of the subject that the family does not hold yet, and the male and the female are met separately.
  - The legendaries already owned got a sex, and nothing was lost.
  - The second Pontifex comes from a new win against the Amiral Infini, at least 7 days after the first.
- **Legendary trades:** with the children of the family and with friends by code, never with the hikers.
  - The trade page and the confirmation say clearly that a legendary given away is gone.
  - A friend's family that already holds the same legendary cannot receive it.
  - Suggested by Edgar.
- **Family trades across iPads:** gifts and offers travel through the family sync.
  - When two iPads decide differently before syncing, the earlier action wins, and a creature never exists twice.
  - Creatures that leave get an id, and a creature that comes back is no longer hidden by an older tombstone.
- **Petit cours:** before an expedition, the zone rule and 3 solved examples taken from the zone's own questions. +15 XP for the companion at the end of the trip, once per day per zone. Suggested by Edgar.
- **Spectacle des Petits Lettrés:** at the first success of a chapter, up to 3 Lettrés put on a show, and each creature of the team earns 3 XP per performer. Suggested by Edgar.
- **Copy:** the text of an idea can be selected and copied; parents can copy the filtered list. Trade pickers have a search field by name.

## v0.46.2 (21/12/2026)

- Trades (request from Jul): every give or trade asks "Tu es sûr ?" first (`tdConfirm`, wraps tdGive, tdOffer, tdAccept, npcTrade, trNew, trAnswer, trAccept).
- A gift between children of the same iPad is now pending (`S.gifts[].st='pend'`) until the other child accepts. If refused, the creature and the ticket go back to the giver, who is told; while pending, the giver can take it back (Reprendre). Offers can be taken back too, and a refused offer is reported to the proposer.
- Gift by code: the friend sees Accepter / Refuser; a refused gift comes back with its ticket (`tdCheck1`, `declined` + `give`). In a swap by code, the friend can take back his answer, which reopens the code. The owner's "Annuler" button is now "Reprendre".
- The hiker's face: an original drawing (hiker with a red bonnet), 10 moods from the average of Joie, Bonheur and Plénitude (`hkFace`, `hkLv`, `HK_MOODS`), with the 10-face scale on the trail page.
- Tests: tests/v0462/t462.py (21 checks). v0.45 tests T20/T21 expected the old instant gift.

## v0.46.1 (21/12/2026)

- Rouage creatures (feedback from Edgar, whose Crantor had 496 points and did not evolve): a stage 2 Rouage creature only evolves after an Expert escape game won at the Île des Énigmes (rule from v0.39). The team page now says so instead of "Encore 0 points"; the type tag showed "undefined Rouage" because `ICON.rouage` was missing (every type now has an icon). Any creature with enough points shows "Prêt à évoluer ! Il évoluera à la fin de ta prochaine partie." Test: tests/v0461/t461.py.

## v0.46.0 (21/12/2026)

- Holiday calendar: the parents page stores several periods (`S.vacs=[{id,from,to,name}]`, about 16 weeks a year, zone C entered by hand), with add and delete, overlap and reversed dates refused. Holiday mode turns on and off by itself (`vacCur`, `vacOn`). The v0.45 single period (`S.vac`) is migrated on load. Sync: the newest list wins (`S.vacts`).
- 12 named trails around Passy, Aravis and Mont-Blanc (`HK_PLACES`: Lac de Passy, Lac Vert, Chalets de Varan, Désert de Platé, Lac d'Anterne, Col des Aravis, Lac des Confins, Lac de Lessy, Lac Bénit, Mont Joly, Aiguillette des Houches, Lac Blanc), each with 8 waypoints. One trail per holiday day, in turn: `hkTrailOf(d)` counts the holiday days of the school year before `d`, so 12 holiday days walk the 12 trails and a skipped day does not shift the rotation. A walked day keeps its trail (`days[d].s`). The route seed includes the trail.
- The three v0.45 trails become levels (Facile, Moyen, Difficile), same rules.
- Hike logbook (view `carnet`, from the trail page, the result page and the parents page): school year (1 Sept to 31 Aug), outings, wins, holiday periods with days done, 12 trail stamps (`p.hk.stamps`, first win date). The 12 stamps give the Grand randonneur badge (+50 coins, once). Sync: union of hike days, earliest stamp.
- The 3-day rule only counts days inside the current period.
- Spec: docs/lexiterra-v046-spec.md/.docx. Tests: tests/v046/t46.py (23 checks).

## v0.45.2 (20/12/2026)

- Codex legendary counter (feedback from Edgar): it counted only the 8 subject legendaries (`MATS[*].leg`) and missed Pontifex (v0.44.0). It now counts every legendary species in `SPL` (group 3): x/9. Test: tests/v0452/t452.py.

## v0.45.1 (20/12/2026)

- Geometry wording (feedback from Edgar, who read "aire" for "périmètre" in the Atelier des Formes): in every geometry question, the word périmètre is shown in orange and aire in blue (`hlGeo`, applied in `drawQ`; SVG and HTML tags untouched, other subjects untouched).
- Corrections now show the calculation: Forge d'Acier `geo()` questions carry an `info` (kept by `mq`), for example "Le tour fait 4 côtés : 36 ÷ 4 = 9 m."; Plateau des Formes perimeter and area corrections include the numbers.
- Test: tests/v0451/t451.py (9 checks). Source: patch451.py.

## v0.45.0 (20/12/2026)

- Holiday mode: the adult page has a "Mode vacances" card (`vacCard`, `S.vac={from,to}`, end date included, hidden in the teacher edition) with a hike calendar per child. While the period is on (`vacOn`), the Sentier des Aravis appears on the world map (`hikeMap`, where the Île des Priorités used to be) and a banner on home.
- Daily hike (run kind `hike`): 8 stages, one per subject (`MATS`), 3 questions each. Zones per subject: difficulties first (done with fewer than 3 stars, or more than 30 % errors in `p.stats`), then zones not done, then review (`hkPools`, `hkRoute`, seeded by date and name, cached in `p.hk.route`). One maths question in three comes from `drillQ`. Checkpoint card after each stage. One hike a day (`p.hk.days[date]`).
- Descent (view `descent`): ski from December to March, paraglider from April to November (`hkWinter`). 10 gates, each a `drillQ` calculation with 3 answers; 8 s per gate (6 s Crêtes, 5 s Sommet). Won hike: 16/24 and 6/10: 1 ticket and 10 coins (Crêtes 15, Sommet 20 coins and 2 tickets). The day is stored before the descent, which can be resumed.
- Hiker gauges per child (`p.hk.joy/hap/ple`, 0 to 100): Joie +2 per gate and +10 per won hike; Bonheur +4 per difficult stage passed and +5 per gift; Plénitude +10 per hike day, +5 when the previous hike was 1 or 2 days before. 3-day rule (`hkDecay`): after 3 days without a hike in the period, a reminder, then Plénitude -10 per further day (applied once). Effects: XP +1 % per 10 points of the average (`hkXp`); Joie 80: an egg every 5 days (`eggDays`); Bonheur 80: eggs hatch after 4 expeditions (`eggG`); mood decor (`hkMood`, dancing hiker and sparkle at 80 everywhere); trails Crêtes (50 everywhere) and Sommet (80), kept once opened.
- Trades (view `trade`), one ticket each: give or offer to another profile of the iPad (`S.gifts`, `S.offers`, shown on the receiver's home); trade with a trail hiker after a won hike (`p.hk.npc`, a species not caught yet); give or swap with a friend on another iPad through the relay with a code such as `chamois-lac-27` (`trKeys`: slot and AES-GCM key derived from the code with HKDF, salt lexiterra-trade-v1; states open, claimed, answered, done, declined; 7-day expiry; `p.held` keeps the creature while it travels; no Worker change). Not tradable: legendaries, gods, creatures of the day, Rouage, the companion, a napping creature, the last creature.
- Sync safety: creatures received, traded or born carry a `uid` and are never merged by species (`mergeP`, `dedupMons`); a creature that leaves adds a tombstone in `p.gone` so an older device cannot bring it back. This also protects the v0.44.0 babies.
- Spec: tests/v045/spec-v0.45.0.md and .docx. Sources: hike45.js, patch45.py. Test: tests/v045/t45.py (32 checks, mocked relay with two browser contexts).

## v0.44.0 (20/12/2026)

- Garden weather (feedback from Edgar: rain grew plants as fast as sun). `GROW=[1,.6,.3,0]`: sun 1, clouds 0.6, rain 0.3, storm 0. The weather of an island follows the pupil's last 20 answers there, so good answers grow the garden faster. The garden card shows the current weather and its growth speed (`ecoWxLine`); the weather tip was rewritten. Plants keep their current growth.
- Archipel des Nombres: the five maths islands (Mines de Cristal, Forge d'Acier, Plateau des Formes, Comptoir de Numéria, Île des Priorités) leave the world map and become one node (`ARCHI`, `archiNode`), which opens the view `archi` with its own map (`archiSvg`). Region drawing is factored into `regNode(r)`, used by both maps. Maths region pages go back to the archipelago. Region coordinates in `REGIONS` are unchanged; the sub-map has its own positions.
- Bridges (`BRIDGES`, ring Cristal-Acier-Formes-Numéria-Priorités-Cristal): a bridge can be started when each of its islands is open and has 3 zones done; 3 paid stages (15, 20, 25 coins). Saved in `p.br[id]={st,stars,day}`.
  - Défi du pont (run kind `pont`): 10 questions, 5 from each island (zones already done, else all its zones, through `zoneQ`). 8/10 or more earns a star, max 3 (10 coins for the first, 5 next).
  - Passage bonus: +5 % XP per finished bridge touching the island of an expedition; +1 coin when two linked islands are played one after the other the same day (once per bridge per day, `p.brLast`).
  - Phare des Nombres (run kind `phare`), open when the 5 bridges are finished: Amiral Infini, 20 questions (4 per island), 3 hearts. Victory: Badge Phare (`p.phare.won`), the legendary Pontifex (once) and 50 coins, then 10 coins.
- Creature babies: a Champion (stage 4) with 1 500 XP is a Parent (`isParent`). A Parent lays an egg every 7 days (`m.egg`), the nest of the Île de la Sieste holds 3 eggs (`p.nest`). An egg hatches after 5 expeditions (`eggTick` at the end of `finishZone`) into a stage-1 creature of the parent's line (`line1`), with `m.par` = parent name; the pupil names it on the result page.
- Spec: tests/v044/spec-v0.44.0.md and .docx. Sources: arch44.js, patch44.py. Test: tests/v044/t44.py (29 checks). Older tests that count books or check NEWS[0] fail on those lines only.

## v0.43.0 (19/12/2026)

- Two linked original books on the world wars (field `orig:1`), CM2 / 6e level (Difficile), 12 chapters of about 400 words and 5 questions each, told at school level (facts named in simple words, no violent details). Same family, the Mermillod of Combeloup, a fictional village of the vallée de Thônes (Haute-Savoie):
  - b10 Les Lettres du front (1914-1918): Germaine, Joseph and little Lucie; mobilisation, the Marne, the farm run by the women, letters and censorship, the Linge, leave, Verdun, mourning, munitionnettes and the Americans, the hospital and the gueules cassées, 11 November 1918, the monument aux morts. Fairy Bleuette (cornflower).
  - b11 Le Secret de l'alpage (1939-1945): Paul and Simone, Joseph's children; the drôle de guerre, the débâcle and the exode, 18 June, Joseph prisoner, Vichy and the two zones, rationing, Hannah hidden under a false name (yellow star, Vél d'Hiv), STO and the maquis, the plateau des Glières, a search, D-Day and the liberation of Haute-Savoie, women's first vote, 8 May 1945, the Shoah and the Righteous Among the Nations. Spirit Edelvia (edelweiss).
- Sources in tests/v043 (b10a, b10b, b11a, b11b, gen43.py, patch43.py, gods43.js). Test: tests/v043/t43b.py (11 checks). Older tests that count books or check NEWS[0] (t41, t42, t411, t43) fail on those lines only.

## v0.42.1 (19/12/2026)

- Bug fix: from v0.39.0, the Plateau des Formes reused the zone ids g1 to g8 of the Île des Horizons. ZONES.gN always pointed to the geometry zone, so every Horizons zone opened a geometry zone (Gare des Voyages -> Grotte des Solides, Arène des Horizons -> Lac de la Symétrie), and both islands shared p.zones.gN and p.stats.gN.
- Geometry zones are now pf1 to pf8 (geoFor, nmbK keys pfN:..., arena questions use the key prefix). Geography keeps g1 to g8.
- Save migration key42 (once per profile, flag k42, also run by norm on synced copies): a shared record goes to the island that left traces (geometry: nmb keys gN:, or Badge Compas for pf8; geography: hg notions of theme gN, or Badge Boussole for g5). With traces of both it is copied to both and listed in p.k42mix, shown on the parents page. nmb keys gN: are renamed pfN:. Festival zone lists that contained gN also get pfN.
- tests/v0421/t43.py (16 checks) reproduces the bug through the interface and forbids duplicate ids (zones, regions, ZONES registry, rooms, scenes, books, creatures). tests/v039/t39.py updated to the pf ids.

## v0.42.0 (19/12/2026)

- De la Terre à la Lune (b9) replaced by a long version: 20 chapters of about 1 900 words (about 4 times the old ones, 38 000 words in all), 8 questions each, level Expert (6e-5e). Sources in tests/v042 (L01-L10, add.py, gen42.py).
- Mid-chapter pause: chapters with a `mid` field show a bookmark box after that paragraph; its button saves the scroll position (lecQuit) and Reprendre reopens at the same place.
- Progress migration (lecB9v2, once per profile, flag lec.b9v=2): the run of old chapters done from chapter 1 is mapped onto the new chapters (LEC_B9MAP), the god Sélénia is kept, an old reading in progress of b9 is reset.
- Tests: tests/v042/t42.py (15 checks); tests/v041/t41.py updated.

## Deploying from the GitHub web interface (one zip, no folders)

The web upload cannot create folders (prof/, eleve/). Install github/deploy-zip.yml once as .github/workflows/deploy-zip.yml in the site repository. Then, for each release, upload lexiterra-vX.Y.Z.zip as is at the root of the repository: the workflow unzips it over the site, deletes the zip and commits, and GitHub Pages republishes. It refuses any zip that contains secrets/ or build.sh. Never upload the build kit zip: the repository is public and the file would stay in its history.

## v0.41.1 (18/12/2026)

- Codex fix (reported by Edgar): two newer creatures reused the keys of two older ones, so the Codex showed Plumet and Engrenor twice and lost the Vent Plumet and the Acier Engrenor. The reading pet is now Calamou and the Rouage creature is now Crantor. Saves are migrated once (key41 in norm, also applied to synced copies).
- Tests: tests/v0411/t411.py (11 checks); tests/v039/t39.py updated for Crantor.

## v0.41.0 (18/12/2026)

- Two more Jules Verne books in the reading corner, CM2 / 6e level (Difficile), 12 chapters of about 500 words and 5 questions each:
  - b8 Voyage au centre de la Terre (1864), god Géolithe.
  - b9 De la Terre à la Lune (1865), goddess Sélénia.
- Tests: tests/v041/t41.py (11 checks).

## v0.40.0 (17/12/2026)

- Book b7 "Le Coffre du grenier", an original story (field `orig:1`: the credit line shows the author without "D'après"). Léo, 10, finds in his grandmother's attic a chest with four objects; each one is the story of a child of the family in a war, told at school level (facts named in simple words, no violent details): Jehan at the siege of Orléans, Jeanne d'Arc and the end of the Hundred Years' War (ch. 2 to 4); Pierre, drummer of the Grande Armée at Austerlitz, in Russia and at Waterloo (ch. 5 to 7); Louis and his sister Marthe, 1914, Verdun, 11 November 1918 (ch. 8 to 10); Suzanne and her friend Rachel, the yellow star, the Vél d'Hiv round-up, the Liberation, the Shoah, the Righteous Among the Nations, peace in Europe (ch. 11 and 12). 12 chapters of about 500 words, 5 questions each (comprehension and inference).
- God Colombelle (white dove with an olive branch), woken up at the end of the book.

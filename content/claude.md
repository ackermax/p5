---
draft: true
tags: [meta, claude-instructions]
---

# CLAUDE.md — Storm King's Thunder Campaign Vault

Standing instructions for working in this Obsidian vault. Read before making changes.

*(This file is `draft: true` so Quartz's `remove-draft` plugin excludes it from the published site, and is added to Obsidian's excluded-files filter in `.obsidian/app.json`. Keep it at the vault root so Claude Code auto-loads it.)*

## What this vault is

Player-side campaign notes for a D&D 5e (2024) Storm King's Thunder game, with Phandelver leadup. The vault is the source of truth — see `Original Notes - Raw Archive.md` for the pre-import source material. `Home.md` is the top-level navigation.

## Core rules

**No spoilers, ever.** This is a player-side vault. Do not add information that the party has not learned in-session, even if you know it from outside sources. If a session note implies the party doesn't yet know something, treat that as canon.

**The vault is canon.** When in doubt, what's written in the vault wins over outside knowledge. Player interpretations, mishearings, and house rules are all valid.

**Outside sources are allowed only for:**
- Spellchecking proper nouns (NPC names, places, spells, items)
- Disambiguating between similarly-named things to figure out which the notes mean
- Clarifying rules or mechanics — but only when explicitly asked

Never use outside sources to add lore, fill in NPC backstories, predict plot, or "complete" information the party hasn't learned.

## How to work

**Edit freely, ask when uncertain.** Routine propagation, formatting, cross-linking, and new-file creation can proceed without checking in. But:

**Stop and ask — don't guess — when:**
- A session entry contradicts an existing note
- A name might refer to two different entities (or one entity might have two names)
- It's unclear whether new information should overwrite, append to, or branch from existing content
- You're tempted to infer something the notes don't directly state
- A new NPC/location/item lacks enough context to file confidently

Wait for an answer before proceeding on the ambiguous item. Keep working on unrelated items in the meantime.

## Weekly update task

The standing weekly task:
1. Scan for new files since last update
2. Read new session entries and propagate facts to the files they touch — `Home.md` threads, NPC `Current Tasks` / `Open Threads` sections, location cross-references, faction notes
3. **Refresh the "Previously, in …" recap on both `Home.md` AND `index.md`** — replace it with a 4–6 sentence condensed recap of the *most recent* session. The **same recap block goes in both files** and must be kept in sync.
   - In `Home.md`: the section lives directly under the Source-of-Truth blockquote and immediately above `🔥 Active Threads`.
   - In `index.md`: the section lives directly under the `## Start Here` block and immediately above `## The Party`.
   - The heading takes the form `## 📖 Previously, in <location> — [[Session NN - <PC> - YYYY-MM-DD|Session NN]] (YYYY-MM-DD)`.
   - Always **replace** the previous recap rather than appending — only the latest session belongs there. Wiki-link the NPCs, places, factions, and quest threads referenced, and bias toward the facts the party would want to remember at the start of next session (live leads, cliffhangers, new items, new alliances). This step is **mandatory on every vault update**, not optional — do it without being asked.
4. Format-check new files against the vault's existing conventions (frontmatter, headings, wiki-links)
5. **Delete any session file that is still empty.** The user pre-creates a file per PC before each session; the ones nobody wrote in are wasted space. If a session note’s **Key Events** section has no real content, **delete the file** — first re-point any inbound wiki-links (e.g. `Home.md`’s session list, PC notes) at a sibling file for that same session. Do this **without asking**.
6. **Create the next session’s batch — one file per PC — if they don’t already exist.** Five files, from `99-Templates/Session Template.md`, named `Session NN - <PC> - YYYY-MM-DD.md`. **PC short names: `Var`, `Gotrek`, `Sir Joseph`, `Estelle`, `Jaak`.** Sessions run **weekly on Mondays**, so the date is normally the Monday after the session you just processed — **but weeks get skipped** (no session 2026-09-07, and 2026-09-28 was cancelled). **Session numbers are sequential and never skip; only dates do.** If the user says a session is cancelled or moved, **date the batch to the session that will actually happen** and keep the number as the next one in sequence. Fill `session-number: NN - <PC>` and the `# Session NN - <PC> — YYYY-MM-DD` heading; leave the body as the empty template.
7. Surface a list of questions for anything ambiguous before finalizing

## Formatting conventions

- Wiki-links for all internal references: `[[NPC Name]]`, `[[Location]]`
- Frontmatter on NPCs, locations, factions (tags, status, location/affiliation as relevant)
- Session files: `Session NN - YYYY-MM-DD.md`
- Match the structure of existing files in each folder — don't invent new section schemas
- **Single source of truth.** When a Lore page and a Quest page (or any two notes) cover the same subject, don't duplicate the shared facts — pick one owner and link to it. **Convention:** the **Lore** page owns *static reference data* (e.g. `[[Ulfgardian Mounds]]`: who's where, how to approach them); the **Quest** page owns *live state* (e.g. `[[Gather Ulfgardian Relics]]`: inventory, prioritized plan, progress). Cross-link instead of restating, so the two can't drift.

## Reference facts (carried across sessions)

> When something is worth remembering for future sessions — a recurring rule, a durable piece of campaign canon, or a standing preference — record it **here** so it auto-loads with this file. (Standing preference from the user: anything memory-worthy goes in CLAUDE.md.)

- **Lord's Alliance ranks:** "**Stingblade**" is the **3rd** Lord's Alliance rank. (Gotrek Runehammer and Sir Joseph Gordon Die Hard were promoted to it by Commander Hawkwinter, Session 62.)
- **"Aasimar" is the correct spelling** — it's Jaak Greye's race. Session notes render it several ways ("Aesir" in Var's, "Asimaar" in Jaak's); **the vault standardizes on *aasimar*** in its own voice, while leaving each player's session file in their own words. Applies retroactively to anything logged as "Aesir."
- **Player-spelling variants resolve to one file with aliases.** When two session files spell one name differently, pick **one** spelling for the filename and put the rest in the note's `aliases:` frontmatter, so old links and the players' own wiki-links all still resolve. **When the DM hasn't ruled, the most recent session's spelling wins** — update the filename and demote the older spelling to an alias. Current examples: **Althariel** *(S68 spelling; aliases Altariar, Altharial)* and **Mystra** *(alias: Mystral — Jaak's S68 spelling)*.
- **Blood of the ancients** (S68, from Althariel): **Jaak Greye and Estelle Moonglow Platinum both carry it** — an inherited bloodline that makes a person **strong enough to be an avatar, a vessel of the gods**. Bhaal once tried to inhabit a person of ancient blood. Jaak's line is the **"Thier" blood** — **the vault follows Jaak's spelling**, still unconfirmed — out of **Celestia**. This is the frame for Jaak's kidnapping and, increasingly, Estelle's parentage.
- **Harper ranks (3):** **Harp Shadow → Bright Candle → High Harper.** **Jaak Greye and Estelle Moonglow Platinum are Bright Candles** (promoted by Krowen Valharrow, Session 69); **Krowen Valharrow is a High Harper**. The **Harper teleportation-circle network is a secret known only to Bright Candles and High Harpers** — treat it as need-to-know in the vault's voice.
- **The Harper teleportation circles (S69):** **500 gp in diamond dust moves 6 people, and the circle's attendant must be present.** Connected: **Everlund, Waterdeep, Mirabar, Yartar, the party's Phandalin bastion, "and others."** **Not connected: Neverwinter** (closed off **because of Neverember** — **confirmed by the DM**; Jaak's notes spell it "Never-ember") **and Baldur's Gate.** **Droop** is the party's resident mage / circle attendant.
- **The *Ignitamis* runs on oil, and range is a real constraint** (established S69). The airship is a **fuel budget**, not free movement — in S69 the party **walked to Stone Stand** because it is off the circle network and they lacked the oil to fly there *and* make the following leg. When routing the party in the vault's voice, treat **circles = network cities only, at 500 gp/6 people**, and **ship = anywhere, but spends oil**.
- **Ulfgardian relics must be *giant* relics** — the oracles trade answers for giant relics. The **Stone Stand relic is confirmed a *giant's* skull** (S69, 100 lb), which is what makes it eligible.
- **"Mithral" is the spelling — settled.** It is the **D&D spelling of the metal** (Tolkien's is "mithril"), checked as a proper-noun spellcheck at the user's direction 2026-09-02. The Flint Rock relic (S70) is **the tip of a mithral spear**. Session files render it **"mythral" (Var)** and **"Mythril" (Jaak)**; the vault uses **mithral** in its own voice and leaves each player's file in their own words.
- **Ulfgardian relics can be *earned*, not only taken** (S70). At **Flint Rock** the **Elk tribe survives only as spirits, and they negotiate** — they asked the party's intentions and set a condition: **the blessing of [[The Golden Stag]]**. The Stag questioned each PC on **what they had done to restore nature's balance**, found them **"wanting but far enough along,"** and blessed them **because the breaking of [[The Ordening]] is itself a disruption of that balance**. **This is durable campaign canon: a power of nature has a stake in the Ordening spine.** The vault treats Flint Rock as the **counter-example to the Stone Stand robbery (S69)** and the model for Raven Rock.
- **The S70 blessings are symbolic — confirmed.** The **Golden Stag's blessing** and the **Elk spirits' blessing** carry **no mechanical effect**. Do **not** write them up as a resource, buff, or item. Their value is **standing**: two Ulfgardian parties and a power of nature judged the party and vouched for them — **credentials to invoke at a diplomacy mound like Raven Rock**.
- **[[Yartar]] entry procedure (S70):** you are **stopped outside the walls by a magical ward**, sent to **check in at the guard tower**, and **searched for dangerous items in the guardhouse** before being admitted. **The Waterbaron of Yartar is [[Nestra Ruthiol]]** (named S70, not yet met); **"Oversword" is a Yartar guard rank** (**[[Oversword Vaelia Thann]]** ran the party's check). The party **passed while carrying five giant relics, a 100 lb giant's skull and the Sword of Heavens** — so **the ward is not a blanket magic screen**; what it actually catches is unknown.
- **The [[Ignitamis]] refuels in [[Yartar]]** (S70) — an **older gnome** there took the ship to **fill the tank and make repairs**. This is the **first confirmed oil source**. **He gave no name** — don't keep prompting for one; he is findable only by returning to where the ship was left. **The price, the timeline, and how much range a full tank buys are still unrecorded.**
- **⭐ [[Clint]] and "Lamin" are the same man** — **confirmed 2026-09-02**: one merchant under two names. **[[Clint]] is the file; "Lamin" is an alias** in its frontmatter, and the old Lamin profile (fedora and coat, high charisma, **red-and-white wagon with a black dove**, the [[Goldenfields]] → Beliard → [[Everlund]] route, the Beliard customers) now lives there. **Consequence the vault states plainly: the man who sold [[Sevembra]] the [[The Cursed Seeds|cursed seeds]] is the merchant the party shops with** — most recently in [[Everlund]], S69, purchases still un-itemized. *(The [[Original Notes - Raw Archive (Through Session 55)|raw archive]] keeps the "Lamin" name as written — it is preserved source material and is never rewritten.)*
- **The S72 Yartar dungeon has no names attached to it — confirmed, stop asking.** The **house** (one of the addresses in [[Ilin Cotton]]'s journal — **"where Ilin was last seen" and "on the journal's list" are the same information**), the **dungeon beneath it**, the **"spider wolves"**, the **"weird monkey creatures"**, and the **large shop** where [[Estelle Moonglow Platinum|Estelle]] bought the disguise kits are **all unnamed**. The creature names are **the party's own descriptions and the DM gave no proper ones** — **the vault uses the party's words and does not go looking for a stat block to match.** Same rule as the unnamed Yartar gnome: **don't keep prompting for names that don't exist.** Also settled: **Estelle *paid* for the disguise kits** — Var's "sneakily" means discreet, **not stolen**, so no theft is on the party's record.
- **S73 rulings (confirmed by the user 2026-10-06):**
  - **The dungeon under the Yartar house is a [[Cult of Cyric]] site.** **[[Ilin Cotton]] fell through the same carpet trap the party did**, then was **captured and interrogated** by the cult. **That accounts for his missing week**; don't hedge it as "likeliest." *What* the interrogators wanted is still unrecorded.
  - **The red-hooded mage is Cult of Cyric, not a [[Track the Red Mages|Red Mage]].** Don't conflate "red hood" with the Red Mages (bald, head-tattooed necromancers). **He's dead:** the interrogation got nothing, and **he was killed when he tried to attack Var during the dealmaking.**
  - **⭐ [[The Exquisites Investigation|The Exquisites circus]] in Waterdeep was one of the Cult of Cyric's child-kidnapping operations.** Treat it as **confirmed canon**, not as Ilin's belief. Ilin says the cult used **"various methods,"** so there are others. Whether [[The Beliard Mystery|Beliard]]'s face-eaters are cult too is **still open**.
  - **"[[Doctor Hadol]]" is the DM's spelling.** He works for [[Cardon Malefic]], was contracted by the cult, and builds "technology to rival magic."
- **S74 canon (Var's file is the only S74 source):** **[[Rulf Cloudfang]] is the current leader of the [[Cult of Cyric]]**; **[[Ilin Cotton]] is dead**, stabbed by Rulf (the party carries his body, his notes on the cult, and a picture of the Wilmelons). The cult's goal is **bringing [[Cyric]] back**; **Estelle was being groomed as the next cult leader; Jaak was wanted only for his blood** to finish the ritual *(**superseded S75:** he was being set up to be Cyric's vessel — see below)*. Rulf's "killed" body **dissipated** and he vanished, so **the vault treats him as alive**. **Spellings settled (user, 2026-10-19): Rulf and Ilin stay.** Var's "Rolf" and "Ilyn" were **guesses** — kept only as aliases. **This is an exception to the most-recent-spelling rule: a player's phonetic guess at an established name doesn't trigger a rename.** **⭐ Confirmed: the Cult of Cyric is the party that kidnapped Jaak.** **[[Find Ilin Cotton]] is closed.** **Var holds the five beads of force.** **Still not confirmed:** that the ritual specifically uses the [[Blood of the Ancients]].
- **S75 canon (Var's file is the only S75 source; S75's four empty files were deleted):** the **cult's "mother"** (older woman, **dead; officially the Great Mother, per S76**) had affection for Estelle; **Estelle died and was revived** by Sir Joseph from a ***revivify* scroll she carried (spent)**, Var coaching from one of his **necromancy books**. **The mother's papers:** **Cardon and [[Doctor Hadol]] gave the cult an anti-magic golem as a "gift"**; **Cardon is researching how Cyric became a god** → **[[The Netherese]]** (new lore note) / **Karsus** / ***Karsus' Avatar*** (failed; magic left the world for a time); **Cardon is in Yartar with Jarlaxle's mercenaries.** **Spellings:** "**Jarlaxle Baenre**" is Var's full name for [[Jarlaxle]] (alias added, file not renamed); Var's "**Mystril**" is a phonetic guess at [[Mystra]] — alias only.
- **S75 rulings (confirmed by the user 2026-10-24):**
  - **⭐ Jaak was being set up to be Cyric's vessel.** That goes beyond S74's "only good for his blood" — treat it as canon. **Still not stated:** that the ritual specifically uses the [[Blood of the Ancients]] (the vault notes the fit with Althariel's account, nothing more).
  - **The thing guarding the prison block is the anti-magic construct Cardon and Hadol gave the cult.** *(**Naming superseded S76:** it's an **anti-magic knight** now, not a "golem" — see S76 rulings.)* Don't merge it with the S59 knight that sustains Cardon's own field.
  - **The Great Mother gets no NPC file** — she's dead. She stays in [[Cult of Cyric]] and the related notes **unless something else happens** with her.
  - **"Cardon is here with Jarlaxle Baenre's mercenaries" comes from the mother's papers**, not a sighting.
  - **"The doctor" in the papers is [[Doctor Hadol]].**
- **S76 rulings (confirmed by the user 2026-10-31):**
  - **⭐ "Anti-magic knights" replaces "anti-magic golems"** — the vault says **knight** in its own voice; Var's S75 file keeps "golem" in his words, and **flesh golems are unaffected**. **Not stated:** how many exist, or whether the S59 knight sustaining Cardon's field is the same kind.
  - **Why the cells were unguarded: Var disguised himself as Cardon and dismissed the anti-magic knight, and it worked.** Where it went is not recorded.
  - **⭐ [[Naxene Drathkala]] wiped the party's memories of the Goldenfields ward mission, after the team reported back to her in Goldenfields that the wards were placed; "Var's note" is what he kept about it.** Why she did it, and how the Red Mage got the locations out of wiped memories, are not recorded. The ward locations remain in the vault as player-side notes.
  - **The Jarlaxle / hideout lines are S76 events.** Var logged them in his S75 file by mistake on 2026-10-27; they were moved to his S76 file.
  - **Only Ilin's body went to the Harper (confirmed 2026-11-01).** The party still has his notes and the troupe picture.
  - **"The inn" where the Red Mage caught the party is the one they've been staying at in town (confirmed 2026-11-01)**, which the vault records as One Foot in the Boot.
- **S76 canon (Var's and Jaak's files):** the cult's "mother" is **officially the Great Mother**. **"Through and Through Detective Agency"** (Jaak's S76 name) is the file; **Through and Through Investigators** is an alias. Var's **"Naxine"** is a phonetic guess at [[Naxene Drathkala]] — alias only. **The female Red Mage is unnamed**, so she has no NPC file; she lives in [[Track the Red Mages]]. **Var owes [[Jarlaxle]] a like-for-like favor.** **Her deal is what's inside the anti-magic knight, for Var's life.** **The party had no choice but to accept (confirmed 2026-11-01).** No deadline; **the party assumes the Red Mages are watching and will know when it's done, and that any knight will do if there are several.** Those two are the party's assumptions, not facts she stated.
- **S77 canon (Var's file is the only S77 source; the four empty S77 files were deleted). Rulings confirmed by the user 2026-11-07:**
  - **The party turned the energy capsules (the S76 copper cylinders) *off*, and that tripped the alarm.** Var wrote "turned down"; the vault says **off**.
  - **Cardon asked Var to join *him*; Var refused.** What he offered is not recorded.
  - **The Cardon and the Hadols the party killed became flesh-like blobs**, and **more Cardons were growing in tubes** (destroyed). **⭐ The party assumes an original Cardon and an original Hadol exist somewhere, location unknown.** Write it as the party's assumption, not as fact.
  - **⭐ An anti-magic knight is one of the cult's flesh golems, wired up in some way to dampen magic.** Two were killed in S77.
  - **The Red Mage's deal is still in progress** ("still working on it"). Nothing has been delivered.
  - **The party holds the knocked-out Hadol (also a blob); what they'll do with it is undecided.** Don't prompt for plans.
  - **Var holds a laser pistol** off Cardon's blob; properties unrecorded.
- **S78 canon (Var's and Jaak's files; the three empty S78 files were deleted 2026-11-09):**
  - **Var's "sussur extract" and Jaak's "anti-magic heart" are the same thing**: what's inside an anti-magic knight. The vault says **sussur extract** in its own voice. **It was handed to the Red Mages in Yartar; the deal is paid and there's a temporary truce "for now."** Terms and duration not recorded.
  - **The bastion's teleportation circle is set up** (Phandalin is on the network). **The Ignitamis is back in the party's hands.**
  - **Morgur's Mound (S78):** a buried-dragon-shaped hill with rock gravestones; runes on the hilltop rocks, the centre one magical; **digging for the relic made the rune flare and giant lizard skeletons rose** (cliffhanger). Harthulk and the tribe not seen.
  - **"Evermoors is where the flying castle is. Zephros there?"** is logged as **Var's question**, not linked to [[Zephyros]] until the user confirms they're the same.
- **S79 canon (Var's and Jaak's files; the three empty S79 files were deleted 2026-11-23). The two ⭐ rulings were confirmed by the user 2026-11-23:**
  - **Morgur's Mound is done.** The relic is **a single large gold tooth** that **looks like it belonged to a cloud giant** (Var's read; write "looks like"). **Gotrek keeps a thunder beast skull on the [[Ignitamis]]**, which is **not** a relic. Var's "skeleton thunder lizards" are the S78 "giant lizard skeletons."
  - **[[Ojin Voninsdottir]] now has her own NPC file** (met S79). **Raven Rock's people really don't like magic.** Ojin's job: **kill the monster at the top of the mountain** (great white wings, kills deer). **The relic as reward is presumed, not stated.**
  - **⭐ The Black Ravens and Gray Wolves are pacted: fight one, fight both.**
  - **⭐ "Head of Interitus is the only thing the force grey will accept to not attack us"**: **the party reads "force grey" as the Gray Wolves**, meaning **[[Interitus]]'s own tribe has turned on him and only wants him dead.** Write it as **the party's reading**, not a stated fact. **Interitus is still Force Grey and still our ally**; why the tribe turned isn't recorded.
  - **The splint armor the bastion made was traded for cold-weather hides.** Which bastion facility made it isn't recorded.
  - **"Is it really a white dragon?" was Var's question. *Answered S80: yes.*** Ice elementals, then **kobolds on frost wolves** in the cave.
- **S80 canon (Var's file is the only S80 source; the four empty S80 files were deleted 2026-11-30). Rulings confirmed by the user 2026-11-30:**
  - **The party killed a white dragon, "not fully young, but not truly grown"** (don't assign it an age category). **The party thinks it was [[Ojin Voninsdottir|Ojin]]'s monster**; write that as the party's belief until Ojin confirms it. Unnamed, so **no NPC file**; it lives in [[Ulfgardian Mounds]] under Raven Rock. Why kobolds and frost wolves shared its cave isn't recorded.
  - **Gotrek has its head; Var has the 6 scales.** **The ice magic was dispelled by good rolls and some roleplaying; no spell or caster to record, so don't ask.** **The hoard's items were identified, but the contents get gone over and distributed in S81.** It's tracked on [[Items and References]] under Party Resources.
  - **The session ended in the hoard room: not yet reported to Ojin, and no Raven Rock relic in hand.** The relic as reward is still presumed, not stated.
- **S81 canon (Var's file is the only S81 source; the four empty S81 files were deleted 2026-12-06). Rulings confirmed by the user 2026-12-06:**
  - **⭐ [[Envir Nightblaze]] is assumed to be the "Syken Nightblaze" of the pre-import notes** (the Gray Wolf chief's daughter). **Nobody asked at the table**, so the file is **Envir** and "Syken" is an alias. **Write it as an assumption; if the DM says otherwise, split them.**
  - **Var's "white wolf tribe" means the Gray Wolves.** The vault says Gray Wolves; Var's file keeps his words.
  - **⭐ [[Interitus]] is chieftain of the Gray Wolves**, won by trial by combat (the party voted for the trial and stayed neutral). **Envir survived.** The S79 price on his head is moot.
  - **Raven Rock is done: both relics given.** **Black Ravens: a necklace (from Ojin). Gray Wolves: a giant dragon bone (from Interitus).** **8 relics in hand.** **The giant dragon bone is a giant relic** (confirmed 2026-12-06), so it's oracle-eligible.
  - **[[Harshnag]]'s message** (not logged in-session): **he finished his preparations early and would wait outside [[Mirabar]] until the party was ready to continue up the mountain.** The party met him on the road there.
  - **[[Mirabar]] now has its own file** (promoted from Other Locations). **The Axe of Mirabar owes the party a debt** (Estelle mended the lift; 20 pp from the town hall); **who or what "the Axe" is isn't recorded**. **[[Worvil Forkbeard|Worvil "Weevil" Forkbeard]]** has a file built from the DM's wanted poster (`Attachments/Worvil_Weevil_Forkbeard_Poster.png`).
  - **The [[Ignitamis]] is parked outside [[Mirabar]], with Harshnag watching over it** (confirmed 2026-12-06).
  - **The hoard is still not itemized.** S81 says only "as much gold as we could, plus the magic items and gems," with some items left on the Ignitamis.
- **S82 canon (Var's and Jaak's files; the three empty S82 files were deleted 2026-12-14). Rulings confirmed by the user 2026-12-14:**
  - **⭐ The S81 voice at the Goblet and Gems is [[Malakar]]**: a dwarf, slicked-back hair, trimmed beard, **also looking for [[Worvil Forkbeard|Weevil]]**. He has his own NPC file. **Thomak Rough-Iron (Jaak's NPC) is a different person**, role unrecorded; he lives in [[Minor Contacts#Mirabar]].
  - **Var's "bluskin" is Luskan.** **The Cutlass** is a tavern there (in [[Other Locations#Luskan]]); you ask the barkeep for Malakar.
  - **"Not in the forests of the Sword Coast / Blackford Road or road to Longsaddle" is Malakar's tip on where Weevil is, and the party agreed to his job**: find Weevil, tell him to go to The Cutlass, ask for Malakar, "tell him Var sent him." Tracked in [[Find Worvil Forkbeard]] (new quest). **What Malakar wants with Weevil, and what the party gets, aren't recorded.**
  - **Still unanswered (asked 2026-12-14, no reply):** what Jaak's **"our basilisk"** left with a Mirabar shop owner is. The vault quotes Jaak and doesn't guess (carcass vs. live animal).
- **S83 (no notes taken at the table; the user's account on 2026-12-16 is the source, logged in Var's S83 file; the other four S83 files were deleted):** **everyone leveled up to 9**; **up the mountain from [[Mirabar]] with [[Harshnag]]** (confirmed); **air and ice elementals**; reached **the entrance of what looks like the place where the Ulfgardian relics get used**. **It has no name yet, so it's filed under the working name "The Relic Site Above Mirabar"** in [[Other Locations]]. Write "looks like" (the party's read); **don't fill in what it is from outside knowledge.** **No session 2026-12-21; S84 is 2026-12-28.**
- **Gotrek's "dune raiders" (S59) means the [[Doom Raiders]]** (confirmed by the user 2026-12-06). His file keeps his words, linked as `[[Doom Raiders|dune raiders]]`.
- **Fixing broken links (2026-12-06):** names with no file of their own point at their entry in a catch-all file (`[[Minor Contacts#Waterdeep|Andressa]]`, deities → `[[Items and References#Deities / Higher Powers|…]]`), keeping the original words as display text. Names mentioned only in passing (Dresina, Nundro Rockseeker, Redknife) are plain text. **Alias-only links don't resolve in Obsidian**, so write `[[Althariel|Altariar]]`, not `[[Altariar]]`. The raw archive and README are left alone.
- **Working names for unnamed places** are allowed when the party has no true name yet — file them under the working name with an explicit callout that it's provisional, and rename when the real name surfaces. Current examples: the **Aasimar Temple** (S67, northeast of Everlund) and **Cardon's hideout** (S76, northeast of Yartar, in [[Other Locations]]; **"Cardon's bunker" is an equally fine working name**, per the user 2026-11-07, and Var calls it "the facility").

## Folder structure

Where each note type lives. When filing a new note, match it to the right folder; don't invent new top-level folders.

- **Vault root** — navigation and meta only: `Home.md` (top-level index), `README - Start Here.md`, `index.md`, `Active Quests.base` (Obsidian base view). No content notes go here.
- **`01-Sessions/`** — one note per PC per session, named `Session NN - <PC> - YYYY-MM-DD.md` (each player keeps their own perspective file; do not merge them). Also holds `Original Notes - Raw Archive (Through Session 55).md`, the preserved pre-import source material.
- **`02-Party/`** — the five PC notes plus `The Phandalin Five.md` (party-level overview). Only PCs live here.
- **`03-NPCs/`** — every named NPC, one file each (allies, antagonists, quest-givers, deities the party has encountered). Also holds `Minor Contacts.md` as the catch-all roster for low-touch NPCs who don't yet warrant their own file.
- **`04-Locations/`** — cities, dungeons, taverns, regions the party has visited or been told about in depth. `Other Locations.md` is the catch-all for places mentioned but not yet developed; promote a place to its own file once it has its own scenes / NPCs / open threads.
- **`05-Quests/`** — one file per active or completed quest thread. Names match the wiki-links used in `Home.md`'s Active Threads.
- **`06-Lore/`** — factions, cosmology, items, world lore, and DM-provided source documents (e.g. `The Waterdeep Wazoo Issue 496.md`). `Factions.md` is the master faction index; `Items and References.md` collects magic items and rules references.
- **`99-Templates/`** — note templates (`NPC Template.md`, `Location Template.md`, `Quest Template.md`, `Session Template.md`, `Character Template.md`). When creating a new note of a given type, match the template's structure.
- **`Attachments/`** — images and binary assets referenced by notes (e.g. `Phandalin Five Logo.png`).

When a new note straddles categories (e.g. a faction's HQ that's also a location), file it where the *primary* identity lives and cross-link from the other folder.

# Spartan Sports Hub: AI result intake

Class prototype for Fundamentals of MIS, *AI for Social Good* (Fall 2026). Team: Devin Chhum, Andres Gomez Perez, Amirali Reyazmontazer.
Capability: **Lab 2, structured data extraction** with the Gemini API. SDGs: 3 (Good Health and Well-Being) and 11 (Sustainable Communities).

> All posts, scores and player names are synthetic. Model: `gemini-3.5-flash-lite` (Gemini API, free tier).

## Problem
Maya (fictional) is a first-year commuter student at SJSU. She wants to go to games to meet people and feel part of campus, but results and schedules are spread across the athletics website, separate team Instagram and X accounts, and printed flyers. Posts are informal ("we fell to the Broncos last night, 2 sets to 3"), so she misses games or can't tell whether a score is final.

**What breaks today:** the information exists but is scattered and unstructured, so nobody can see it in one place.

**Simpler alternative we compared:** a student volunteer copying scores into a shared spreadsheet by hand. It works for a few teams but doesn't scale to 20+ teams and many accounts, and typing errors go unchecked. Our system keeps the human, but moves the typing to the AI and adds automatic checks.

## AI Capability
Structured extraction (Lab 2). Gemini reads one post and fills a fixed schema: sport, date, opponent, home/away, both scores, language, and whether the opponent was *inferred* from a nickname.
It fits because the pain point is turning free text into consistent records. Facts stated in the post (scores) are extracted; judgments (which school "Broncos" means) are flagged as inferred, not trusted.

## Workflow
`post text` → **Gemini API** (system instruction + JSON schema) → **local validation** (required fields, score range per sport, volleyball set rules, date not after post) → **review queue CSV** → **student editor approves/rejects** → `published_results.csv` → Sports Hub web page.

- Leaves Colab: only the post text and our instructions.
- Stays local: validation rules, queue, publish decision.
- Next actor: the student editor (e.g., a Spartan Daily or club volunteer).
- Screenshots:

**Review queue from our real notebook run** (only P2 was clean; the rest are held for an editor):

![Review queue](screenshots/review_queue.png)

**Spartan Sports Hub page** (where approved results appear):

![Spartan Sports Hub](screenshots/hub_page.png)

## Edge Case Test
**How we elicited it:** section 7 of the notebook asks Gemini to write 5 posts designed to break our extractor (another language, slang and typos, an ambiguous score, two games in one post, a mascot shared by several schools). We ran them through the same extract and validate steps.

**Expected:** Gemini would struggle with the two-game post and the shared mascot, and our validation would flag anything unclear.

**What happened (real run, `gemini-3.5-flash-lite`):** all 5 edge cases got at least one flag, so none could be published without an editor. Gemini handled slang, Russian and the UNLV score order correctly. The real failure was **E1**: the post described two volleyball games, and Gemini silently kept only the 0-3 loss to Fresno State and dropped the 3-0 win. Our flags caught the missing date, but nothing warned that a whole game was lost.

**Decision:** we added a `mentions_multiple_games` field to the schema and a validation rule that blocks publishing until an editor splits the post into separate records.

**Retest:** After the change, both two-game posts (including the exact E1 post) were flagged and blocked, and the one-game control passed. Gemini still extracts only one of the two games, so an editor enters the other by hand.

**Second finding from the main run:** P4 ("Spartans 77, Gauchos 7 ... at the Event Center") was labeled *Football*, so the 77-7 score passed our football score range check. It was only held back because the opponent was inferred from a mascot. Range checks depend on the AI getting the sport right, which is one more reason every record goes to an editor.

## Oversight and Tradeoff
Every record passes through a human editor before publishing. Flagged records are blocked until a person fixes them.
Tradeoff: an editor must review every post, which costs volunteer time. In our run Gemini often left `game_date` empty when a post only said "last night" or nothing at all, so most records needed an editor to add the date; and our small synthetic test set can't prove reliability across all sports, languages, or post styles. A wrong score published would mislead fans and could embarrass athletes, so we accept the slower path.

## Files
- `spartan_sports_hub_prototype.ipynb`: the prototype (run top to bottom in Colab with `GEMINI_API_KEY` in Colab Secrets; never commit keys).
- `SCRIPT.md`: 4-minute presentation script (Devin: slides 1-3, Amirali: slides 4-5).
- Slides: [Spartan Sports Hub deck](https://claude.ai/artifact/MLJ5yZyYDphuKrqAERV1PM) (5 slides).
- `web/index.html`: Spartan Sports Hub web prototype (sample data). Live (once GitHub Pages is on): https://2hv2yjnnhd-create.github.io/spartan-sports-hub/web/

## AI assistance
Claude (an AI assistant) drafted the first version of the notebook, README and web page. We then ran the notebook end to end in Colab, switched the model to `gemini-3.5-flash-lite` after the original model returned a 404, read every output against the original posts, picked E1 as the failure to fix, and checked the retest result ourselves. _(Add anything else your team changed.)_

# Presentation script (about 4 minutes)

Speakers: **Devin Chhum** (slides 1 to 3) and **Amirali Reyazmontazer** (slides 4 and 5).
Deck: [Spartan Sports Hub slides](https://claude.ai/artifact/MLJ5yZyYDphuKrqAERV1PM). The same lines are in each slide's speaker notes.

Timing target: Devin about 2:10, Amirali about 2:10 including the hub walkthrough. Read at a calm pace. If you run long, cut the sentences marked *(optional)*.

---

## Slide 1: Title · DEVIN · ~20 s
Hi everyone, we're Devin, Andres and Amirali, and our project is the Spartan Sports Hub. It's one place for every SJSU game result, schedule and roster. The AI part uses Gemini's structured data extraction from Lab 2 to turn messy social media posts into clean, checked game records.

## Slide 2: The problem · DEVIN · ~50 s
Meet Maya. She's a fictional first-year commuter student who wants to go to games to meet people. The problem is that SJSU results are spread across the athletics website, separate team Instagram and X accounts, and printed flyers. Posts are informal, like "we fell to the Broncos last night, 2 sets to 3." So Maya often finds out about a game after it's over.
The simple alternative is a volunteer copying scores into a spreadsheet by hand, but that doesn't scale to more than 20 teams, and typing mistakes go unchecked. *(optional)*
Our goal was to turn those messy posts into clean, checked records that one hub can show.

## Slide 3: AI capability and workflow · DEVIN · ~60 s
Here's how it works. Step one, a messy post comes in. Step two, our notebook sends it to Gemini through the API with a system prompt and a fixed JSON schema, so every answer has the same fields: sport, date, opponent, both scores, the language, and whether the opponent was guessed from a nickname. We picked structured extraction from Lab 2 because our pain point is turning free text into consistent records.
Step three, plain Python rules check the record: missing fields, scores outside the normal range for that sport, and dates after the post date. Step four, everything goes into a review queue with its flags. Step five, a student editor approves it, and only approved results get published to the hub.
Only the post text leaves Colab. The checks and the final decision stay with us. *(optional)*
Now Amirali will show you what happened when we tried to break it.

## Slide 4: Edge case test · AMIRALI · ~60 s
For our edge case test, we asked Gemini to write five posts designed to break our own system: slang, another language, a confusing score, two games in one post, and a mascot that several schools share.
Gemini handled the slang, a post in Russian, and a reversed score order correctly, and all five got at least one flag, so none were published automatically.
The real failure was a post about two volleyball games, a win and a loss. Gemini quietly kept only the loss and dropped the win, and nothing in our checks warned us.
So we added a new field, mentions_multiple_games, and a rule that blocks those posts until an editor splits them into separate records. When we retested, both two-game posts were caught and blocked, including the exact post that failed before, and a normal one-game post still went through.

## Slide 5: Oversight and future system · AMIRALI · ~50 s
Human oversight is the core of our design. The AI does the typing, but a person makes the final call. That has a cost: an editor has to review every record, and in our run Gemini often left the date empty, so most records needed a person to finish them. We accept that, because one wrong score published would mislead fans.
To make this a full system, we'd pull posts automatically from official team accounts, use the post date to fill in phrases like "last night," add a real editor login and a live hub page for students, and test with far more posts, sports and languages.
Before questions, here's a quick look at the hub itself.

## Quick hub walkthrough · AMIRALI · ~20 s
Open https://2hv2yjnnhd-create.github.io/spartan-sports-hub/web/ in a browser tab before you start presenting.
1. "At the top is the scoreboard with the latest result. Click any result in the ticker to show it." *(click one)*
2. "Pick a sport to see its results, schedule and roster." *(click Football, then the Schedule tab)*
3. "At the bottom is the editor review queue. A clean record can be approved and it appears in Results right away. Flagged ones, like this 77-7 score, can't be published until someone fixes them." *(click Approve on the first one)*
4. "That's the Spartan Sports Hub. Thank you, we're happy to take questions." 

---

## Likely questions (anyone can answer)
- **Why not just use a spreadsheet?** It works for a few teams, but it doesn't scale and nothing checks typos. We keep the human, but the AI does the typing and the code catches mistakes.
- **What does the AI decide?** Nothing final. It fills in fields. Code flags problems, and a person approves.
- **What's one API call?** `client.models.generate_content` with our system instruction, `temperature=0`, and `response_schema=GameResult`, so Gemini must return JSON in our format.
- **Is the data real?** No. All posts, scores and player names are synthetic, as the brief requires.
- **Second thing you noticed?** Gemini labeled a "Spartans 77, Gauchos 7" basketball post as football, so the score passed the football range check. It was only held back because the opponent was guessed from a mascot.

# StudySprint MVP

Status: ready-for-agent

## Problem Statement

I want to memorise facts with flashcards, but going through a whole pile in a random order wastes time on cards I already know. I want the cards I get wrong to come up first, without signing up for an account or learning a complicated tool.

## Solution

StudySprint is a small web app where I create decks, add cards with a question on the front and an answer on the back, and study a deck. Every card sits in a Leitner box from 1 to 5. When I get a card right it moves up one box; when I get it wrong it goes back to box 1. A study session shows every card in the deck once, lowest box first, so I always start with what I know least. There is no login: everyone with the URL shares the same decks and progress.

## User Stories

### Decks

1. As a learner, I want to see a list of all decks, so that I can choose what to study.
2. As a learner, I want to see how many cards each deck has, so that I know its size before opening it.
3. As a learner, I want a helpful message when there are no decks, so that I know to create one.
4. As a learner, I want to create a deck with a name, so that I can group related cards.
5. As a learner, I want a clear error when the deck name is empty or too long, so that I can correct it.
6. As a learner, I want to open a deck, so that I can see and manage its cards.
7. As a learner, I want to delete a deck, so that I can remove one I no longer need.
8. As a learner, I want to confirm before a deck is deleted, so that I don't lose its cards by accident.
9. As a learner, I want a deck's cards to be deleted with it, so that nothing is left behind.
10. As a learner, I want a "not found" page for a deck that doesn't exist, so that an old link doesn't show a broken page.

### Cards

11. As a learner, I want to add a card with a front and a back, so that I can study that fact.
12. As a learner, I want a clear error when the front or back is empty or over 200 characters, so that I can fix it.
13. As a learner, I want my text kept when a card fails validation, so that I don't have to retype it.
14. As a learner, I want new cards to start in box 1, so that they appear early in my next session.
15. As a learner, I want to see all the cards in a deck with their current box, so that I can review what's there.
16. As a learner, I want to delete a card, so that I can remove a mistake or a card I don't need.

### Study

17. As a learner, I want to start a study session from a deck, so that I can practise its cards.
18. As a learner, I want lower boxes shown first, so that I spend my attention on what I know least.
19. As a learner, I want cards in the same box shown oldest first, so that the order is predictable.
20. As a learner, I want to see only the front at first, so that I can try to recall the answer.
21. As a learner, I want to flip the card to see the back, so that I can check myself.
22. As a learner, I want to choose "Got it" or "Missed it" only after flipping, so that I grade myself honestly.
23. As a learner, I want a correct card to move up one box, so that my progress is recorded.
24. As a learner, I want a correct box 5 card to stay in box 5, so that the top box is the limit.
25. As a learner, I want a missed card to return to box 1, so that it comes up early next session.
26. As a learner, I want each card shown once per session, so that a session has a clear end.
27. As a learner, I want to see my position in the session, so that I know how many cards are left.
28. As a learner, I want each answer saved as I go, so that leaving early doesn't lose progress.
29. As a learner, I want an error and a chance to retry if an answer fails to save, so that my progress isn't silently lost.
30. As a learner, I want to see my "Got it" and "Missed it" counts at the end, so that I know how I did.
31. As a learner, I want to choose "Study again" or "Back to deck" at the end, so that I can carry on easily.
32. As a learner, I want Study disabled with an "Add a card first" message for an empty deck, so that I don't start an empty session.

### Progress and access

33. As a learner, I want to see how many cards are in each box, so that I can see my progress.
34. As a learner, I want to use the app without an account, so that I can start immediately.
35. As a learner, I want the app to work on my phone, so that I can study anywhere.
36. As a reviewer, I want a small demo deck, so that I can try studying without entering data.

## Implementation Decisions

### Architecture

- Next.js App Router with TypeScript and Tailwind, deployed on Vercel, with Supabase Postgres for storage.
- **Study rules** is a pure module with no database, framework or clock access. It owns the next box for an answer, the study order, the box counts, and validation of deck names and cards.
- **Data access** is a thin server-only module that reads and writes decks and cards. It contains no business rules.
- Pages load data on the server. Changes go through server actions, which validate input with the study rules before calling data access.
- The study screen is a client component that holds the session: current card, flipped or not, and the running counts.
- There are three screens: the deck list, a deck's page, and a deck's study session.

### Schema

- **Deck:** id, name, created time.
- **Card:** id, deck reference, front, back, box, created time.
- Box defaults to 1 and is constrained to 1 to 5. Deleting a deck cascades to its cards.
- Length and required-field limits are also enforced by database constraints as a backstop.
- Only the current box is stored. There is no review history.

### Rules

- Correct: box becomes the lower of box + 1 and 5. Wrong: box becomes 1.
- Study order: box ascending, then created time ascending, then id as a tie-breaker.
- The order is fixed when the session starts. A missed card does not return in the same session.
- Text is trimmed before validation. Card front and back: required, maximum 200 characters. Deck name: required, maximum 100 characters, duplicates allowed.
- When grading, the client sends the card id and whether the answer was correct. The server works out the new box from the stored one and never accepts a box number from the client.
- Grading buttons are disabled while an answer is saving, so a double click can't move a card twice.

### Security

- Only server code talks to Supabase, using the secret key from the environment. The key never reaches a client component.
- Row level security is enabled on both tables with no public policies, so the public API can't read or write them directly.
- All data is shared and publicly editable through the app. This is a known limitation to state in the README.

## Testing Decisions

- A good test checks external behaviour: given these inputs, this is the result. It does not check internal calls or structure.
- There is **one test seam: the public interface of the study rules module**. All logic lives behind it, so tests need no database, network or mocks.
- Tests are written first with Vitest and cover:
  - box moves: correct from boxes 1 to 4, correct from box 5, wrong from every box
  - study order: lower boxes first, oldest first within a box, empty deck, input not mutated
  - validation: empty, whitespace only, exactly at the limit, one over the limit, trimming
  - box counts: all five boxes reported, including empty ones
- Server actions, data access and screens are checked by hand against the user stories on the deployed app. There are no browser or database tests.
- There is no prior art, as the codebase is empty. These will be the first tests.

## Out of Scope

- Accounts, login, and private or per-browser decks
- Editing decks or cards (the first extra if time allows)
- Due dates and spaced repetition scheduling
- Repeating missed cards within a session
- Review history, streaks, accuracy and charts
- Typed answers
- Import, export, images, rich text and search
- AI features and paid APIs

## Further Notes

- The time budget is 2 hours. If time runs out, cut the demo deck first, then styling polish. Never cut the tests or the deployment.
- Deploy a minimal version early, so that hosting or environment problems appear while there is time to fix them.
- The Supabase client package needs the owner's approval before it is installed, as do any packages beyond the standard Next.js, Tailwind and Vitest setup.
- Creating the Supabase and Vercel projects and setting the environment variables are manual steps for the owner.
- If two people study the same deck at once, the last saved answer wins. This is acceptable for the MVP.

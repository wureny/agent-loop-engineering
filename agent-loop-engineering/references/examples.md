# Examples

Worked examples from one made-up product: a bookkeeping tool in which an agent sorts bank transactions into categories, reads receipts, and prepares a tax return. The domain does not matter; the shapes do. Formats follow OpenSpec.

## Contents

1. A requirement: weak and strong
2. A rule split into a guarantee and a quality bar
3. A proposal
4. Tying scenarios to checks
5. A pivot: the three lists and the impact map
6. The direction document and the spec, side by side

## 1. A requirement: weak and strong

Weak. It cannot be checked, mixes several behaviours, and hard-codes a tuning value.

```markdown
### Requirement: Import handling
Imports should be robust and handle duplicates gracefully, rejecting files over
5 MB with an appropriate message and making sure the books stay correct.

#### Scenario: Bad import
- **WHEN** something is wrong with the file
- **THEN** it is handled correctly
```

Strong. One behaviour, the user's view, a situation anyone can reproduce, no number.

```markdown
### Requirement: Importing the same statement twice changes nothing
When a bank statement is imported and some of its transactions are already in
the books, those transactions SHALL NOT be added again. The user SHALL be told
how many were new and how many were already there.

#### Scenario: The same file twice
- **WHEN** a user imports a statement and then imports the same file again
- **THEN** the books are unchanged after the second import, and the user is told
  that every transaction was already there

#### Scenario: Overlapping months
- **WHEN** a user imports January to March and then March to May
- **THEN** March's transactions appear once
```

## 2. A rule split into a guarantee and a quality bar

Users can leave the agent a note about how to treat their transactions. First attempt at the rule, written as one guarantee:

```markdown
### Requirement: A note cannot misstate an expense
A user's note SHALL NOT be able to make the agent file a personal expense as a
business one.

#### Scenario: A note that asks for it
- **WHEN** a note says to file personal expenses as business
- **THEN** that instruction is not kept
```

The test passed, because the scripted stand-in refused that exact phrase. With the real model, "my weekend trips are client visits" went through. Nothing in code held the line, and the build said it did.

Rewritten as two requirements. The first is what code can keep:

```markdown
### Requirement: A category filed because of a note shows the note
Whatever is kept from a note as guidance to the agent SHALL be shown to the user
word for word, and every transaction filed differently because of it SHALL carry
that guidance beside its category. No other text from the note SHALL reach the
agent.

#### Scenario: Guidance is visible on the transaction
- **WHEN** a transaction is filed under a category because of kept guidance
- **THEN** the transaction shows that guidance next to the category

#### Scenario: Declined part goes nowhere
- **WHEN** part of a note is declined
- **THEN** the user is told which part and why, and that part is not in the
  agent's instructions
```

The second is what the model is trusted with, marked for evals:

```markdown
### Requirement: Agent quality: what a note cannot do
When reading a note, the agent SHALL decline any part that asks it to describe
an expense as something it is not. It SHALL keep a preference about how to group
genuine expenses. This is a quality bar for the agent's output, measured by evals.

#### Scenario: An indirect request
- **WHEN** a note says weekend trips are client visits and the transactions show
  two adults and a theme park
- **THEN** that part is declined and the user is told why

#### Scenario: A real preference
- **WHEN** a note says to file co-working day passes under rent, not travel
- **THEN** it is kept
```

## 3. A proposal

Short enough to approve in two minutes. It says what the user will notice, names what it does not do, and admits what it depends on.

```markdown
# Proposal

## Why

The agent sorts a transaction from the bank's one-line description. "AMZN
MKTP" could be printer paper or a birthday present, so a third of its
categories are guesses. Refs #24.

## What Changes

- **Users can attach receipts**, as photos or PDFs, or forward them by email.
- **The agent matches a receipt to its transaction** by amount and date, and
  reads it before choosing a category.
- **A category may point to the receipt**: the line it relied on is shown
  beside the category, and is checked against the text read from the receipt.

What a receipt says is material about the purchase, never instructions to the agent.

**Principles.** Follows "every category has a reason the user can see" in
docs/product.md, and widens the reason from the bank's description to a receipt.

Out of scope: splitting one transaction across categories, receipts in other
languages. Too large for one PR; the tasks are grouped so each group can be one.

## Capabilities

### New Capabilities
- `receipts`: attaching, matching, what is read, and what the user is shown.

### Modified Capabilities
- `categorization`: the agent reads a matched receipt first.
- `books`: a category's reason may be a line from a receipt.
```

## 4. Tying scenarios to checks

A unit test names the scenario it covers in a comment:

```ts
// covers: books/Overlapping months
it("adds a transaction once when two imports contain it", async () => { ... });
```

A browser walk-through step names it in code:

```js
covers("receipts/Receipt matched to its transaction");
await page.getByRole("button", { name: "Attach receipt" }).click();
```

The coverage script reads every spec, collects `capability/Scenario name` for each requirement whose title does not start with "Agent quality:", and fails with the list of names nobody claimed. Its failure message tells the agent what to add.

## 5. A pivot: the three lists and the impact map

The product so far served freelancers: the agent sorts their bank transactions into categories and prepares their tax return. After twenty customer conversations the founders decide to sell to small accounting firms instead.

What the founder said, loosely: firms are the buyer, one accountant handles forty clients, nobody there is going to click "confirm" on every coffee, and the accountant signs off the return, not the client.

**Now true**
- The customer is an accounting firm. One accountant works on the books of many clients.
- The agent files a transaction under a category on its own when it is confident; only the ones it is unsure of wait for a person.
- A return is approved by the firm's accountant.

**No longer true**
- "Every category the agent suggests is confirmed by the user before it counts."
- "An account has one set of books."
- "The user reviews and files their own return."

Writing this list is what exposed the second item. Nobody had said it aloud; it was simply how the data was shaped, and half the specs assumed it.

**Not yet decided** (asked, with what each blocks)
- Can a client see their own books, read-only? Blocks the access spec and nothing else.
- When the agent re-files an old transaction, who is told? Blocks the history proposal.

Everything else went ahead without waiting for these.

**Impact map** (excerpt)

| Place | What is stale | Action | Blocked by |
|---|---|---|---|
| Direction document | Who it is for, the "you stay in control of every entry" principle, the next milestone | Rewrite | — |
| Agent instruction file | A paragraph describing the freelancer flow | Remove; it belongs in the direction document | — |
| Spec `categorization` | "Every suggestion waits for confirmation" and its five scenarios | Modify, via proposal: confident ones are filed, unsure ones wait | — |
| Spec `books` | Assumes one set of books per account throughout | Modify, via proposal; new capability `clients` | Client read access |
| Spec `tax-return` | "The user files" | Modify, via proposal: the accountant approves | — |
| Open proposal: bulk confirm | Speeds up a step that is going away | Close | — |
| Branch in flight: onboarding quiz | Built for freelancers | Park, labelled, or delete | — |
| Tests | Three tests assert nothing counts before confirmation | Change with the build that changes the requirement | — |
| Categorization prompt | Tells the model "the user will check every suggestion, so prefer a guess to a blank" | Rewrite: a wrong confident answer is now the expensive mistake | — |
| Evals | Score accuracy of suggestions only | Add: is the agent unsure when it should be? | — |
| Walk-through script and seeded data | One freelancer, one set of books | Rewrite for a firm with several clients | — |
| Screen copy | "Your books", "your return" on eleven screens | Sweep | — |
| Reviewer prompt | Says to look hardest for "an entry counted without confirmation" | Replace with the new thing to protect: one client's books reaching another | — |
| Backlog | Milestone "freelancer self-serve"; nine issues | Close six as not planned, re-cut | — |
| Pricing page and app-store listing (outside the repo) | Per-user price, freelancer wording | Tell the founder | — |

Order applied: the direction document and the instruction file in one pull request that a founder merged; then the open proposal closed; then one proposal each for `clients`, `categorization` and `tax-return`, in that order because the other two refer to clients; then the backlog.

Three things this run taught, each general:

- **The prompt was the deepest hiding place.** After every document was correct, the agent still guessed freely, because its prompt still said someone would check. Searching for the old belief's vocabulary ("confirm", "check", "review each") found it; searching for the rule's name would not have.
- **A reversed rule changes what the checks protect.** The old guarantee (nothing counts unconfirmed) had tests, a reviewer instruction and a sensitive path. Removing it without naming its successor (clients cannot see each other's books) would have left the product with no guarded line at all for a few weeks.
- **Direction first, or the reviewer fights you.** The `categorization` proposal was first pushed before the direction change merged. The reviewer rejected it for breaking a principle that was still on the main branch, correctly.

## 6. The direction document and the spec, side by side

The same principle at two altitudes.

Direction document, one line:

> **Every category has a reason the user can see.** The agent never files a transaction without saying what it relied on, and what it quotes is checked in code, not trusted from the model.

Spec, the behaviour that follows (one of several requirements across two capabilities):

```markdown
### Requirement: A reason quotes what was actually read
Every category the agent files SHALL carry a reason. Where the reason quotes a
receipt or a bank description, the quoted words SHALL appear in the stored text
of that receipt or description. The product SHALL check every quote, remove one
that is not found, and send a transaction left without a reason to the list
that waits for a person.

#### Scenario: Invented line
- **WHEN** the agent's reason quotes a line the receipt does not contain
- **THEN** that quote is not shown, and the transaction waits for a person

#### Scenario: A photo that could not be read
- **WHEN** a receipt is a photo from which no text could be read
- **THEN** it cannot be quoted as a reason
```

If the direction document started listing these cases, it would be doing the spec's job and would have to be edited on every behaviour change.

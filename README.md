# NovaPay · AI-Agent-Driven Bug Fix & Regression Testing on AWS

**Role:** Software Engineer (Dev & QA) · **Engagement:** hands-on, based on a real fintech scenario, on a payments
platform deployed in my own AWS account · **Stack:** Python · AWS Lambda · API Gateway · DynamoDB · pytest · Claude Code ·
Git/GitHub

![Solution architecture](architecture.png)

## The problem
A merchant reported a mismatch on a $10.59 purchase: the receipt said **$10.59**, but the dashboard recorded **$10.58**.
In a payments platform, one cent off is a financial accuracy defect, and it repeats on every affected sale. The team's
rule for money: every amount is a whole number of cents, never a float.

I work on credit card dispute recovery in my day job, so I know firsthand that a mismatch between what a customer sees
and what the system records is exactly what turns into a dispute.

## What I did (directing a team of AI agents)
- Set up a team of role agents in Claude Code (`qa-engineer`, `backend-developer`, defined as files in
  `.claude/agents/`) and a `CLAUDE.md` that states the money rule at the very top.
- Reproduced the defect with the exact cart: $4.85 + $3.55 + $2.19.
- Had the `qa-engineer` agent prove it with a regression test that failed (red) before any fix.
- Had the `backend-developer` agent run the root cause analysis and fix the money math on its own branch
  (`fix/one-cent-rounding`).
- Reviewed every plan before saying go, reviewed the pull request myself, and merged it.
- **My part:** I briefed each agent with a scoped request (which agent, where to look, what to report, what not to
  change) and asked for a plan before any action. I checked that the test asserted the exact amount in cents and the
  saved record, not just the API response. When pytest was missing, the agent offered two options; I chose an isolated
  virtual environment over installing into the system Python. Before merging, I read the diff to confirm that no float
  touched money anywhere in the payment and receipt path.

## Results
- **Root cause found:** Python adds 4.85 + 3.55 + 2.19 as `10.589999999999998`, and `int(price * 100)` cut it to
  1058 cents. The receipt was formatted from the float, so it rounded to $10.59 while the database saved one cent less.
- **Fix:** money counted in whole cents from the start (`Decimal` with explicit `ROUND_HALF_UP`), in
  `app/api/novapay_api.py`.
- **Regression test:** `1 failed` (`assert 1058 == 1059`) before the fix, **8 passed** after, including a single
  latte (485 cents; the old code stored 484) and a cart that was already correct (780 cents) as a guard.
- **Verified end to end on the live deployment:** deployed with `novapay deploy`, bought the same cart again: **$10.59** on
  the receipt and on the dashboard.
- **Shipped through review:** a pull request with a plain-words description (what changed, why, how it was tested),
  reviewed and merged.

## The test
~~~python
def test_bean_and_bloom_cart_is_1059_cents():
    """Bean & Bloom ticket: receipt said $10.59, dashboard said $10.58.

    Oat Milk Latte $4.85 + Blueberry Muffin $3.55 + Chocolate Chip Cookie $2.19 = 1059 cents, exactly.
    """
    app, payment, _ = buy("oat-latte", "blueberry-muffin", "choc-cookie")
    assert isinstance(payment["amount_cents"], int)
    assert payment["amount_cents"] == 1059
    saved = app.store.get("payments", payment["id"])
    assert saved["amount_cents"] == 1059
~~~

## The fix
~~~python
def price_to_cents(price):
    """Turns a text price like "4.85" into whole cents (485), never through a float."""
    return int((Decimal(price) * 100).quantize(Decimal("1"), rounding=ROUND_HALF_UP))


def cart_total_cents(cart):
    """Adds up the cart. Returns the total in whole cents."""
    total = 0
    for line in cart:
        total += price_to_cents(line["price"]) * line["qty"]
    return total
~~~

## Evidence
| What it shows | Screenshot |
|---|---|
| The agent's plan and my "go" | ![plan](01-plan-and-go.png) |
| The agents and CLAUDE.md with the money rule | ![agents](02-agents-and-claude-md.png) |
| The defect: receipt $10.59 | ![receipt](03a-receipt.png) |
| The defect: dashboard $10.58 | ![bug](03b-dashboard-bug.png) |
| The regression test, red | ![red](04a-test-red.png) |
| The fix and the tests, green | ![green](04b-test-green.png) |
| The merged pull request and the history | ![pr](05-merged-pr-and-history.png) |
| The live dashboard at $10.59 after the deploy | ![live](06-live-dashboard.png) |

## How it works
1. Reproduce the defect with the exact cart in a copy of the app.
2. Prove it with a test that fails.
3. Fix the money math, run the tests until they pass, and deploy.
4. Buy the same cart again on the live app, then review and merge the pull request.

## What I learned
- **Directing AI agents:** give each agent one role and hard limits (the QA agent never edits code, the developer
  never edits tests), and they move fast without stepping on each other.
- **Reviewing agents' work:** "plan first, wait for my OK" turns the agent into a colleague whose plan I approve,
  and "done means checked" means I verify the push, the diff and the live result myself.
- **Money and floating point:** passing tests can hide a money bug. The original suite only tested a round $3.00
  price, so the lost cent never showed up. Store whole cents, or use `Decimal` with explicit rounding.

---
Alex Osei · [LinkedIn](https://www.linkedin.com/in/alex-osei)

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).

# LevelUp Air support assistant: launch memo

Week 1 assignment of the AI System Design Bootcamp by LevelUp Labs. A storm grounded half the fleet, 4,000 cancellation emails piled up, and I tested whether an open-weight model can draft the replies.

**Models:** Qwen/Qwen3-1.7B and Qwen/Qwen3-4B, run on a Colab T4 GPU.

## My call

**Decision:** Go, with conditions

**Why:** An open-weight model can handle routine cancellation and delay drafts within budget, but it needs strict system rules, fixed context-trimming logic, and reliable math verification. With human review for policy gaps and claimed exceptions, it can safely clear the backlog without exposing the airline to false promises.

**Launch settings:** [Your winning setup from Challenge 4, e.g., Larger, thinking off], final system prompt (with policy, math example, language rule, and escalation rule), and fixed context-trimming that always preserves history[0] (the policy) and key booking facts.

**What still needs a person:** All requests outside the written policy (pets, hotels, baggage, credit expiry, refund timelines), any claimed verbal exception or prior approval, and double-checking non-round or multi-ticket refund/credit calculations.

## What I found

### My prompt against my manager's

I judged each reply to the 10 test emails against its correct answer.

| Prompt | Emails right | Tokens |
|---|---|---|
| My manager's | 9 of 10 | 71 |
| My best (2 tries) | 10 of 10 | 111 |

My prompt got **1 more email right** than my manager's. The challenges used my prompt.

My prompt:

```
You are the support assistant for LevelUp Air.
If we cancel your flight, you can choose a full refund to your original payment method, or travel credit worth 120% of the fare.
If your flight is delayed, we don't offer refunds or credit, and you can rebook for free.
provide alternate flights if any there for same source and destination
full refund automatically if user ask immediately
provide alternate flights if any there for same source and destination
full refund automatically if user ask immediately
Reply in 3 sentences or fewer.
```

### Challenge 1: language expansion

| Language | Emails | Mean input | Mean output | Cost per 1,000 |
|---|---|---|---|---|
| English | 10 | 163.1 | 26.4 | $2.951 |
| Spanish | 5 | 167.2 | 33.8 | $3.362 |
| Hindi | 5 | 215.0 | 111.0 | $7.700 |

Assumed prices per million tokens are $10 input and $50 output, without prompt caching. I used 10 English emails for the baseline and 5 matched cases for each new language.

**Language rule:** Answer the customer directly in {language} only. Do not repeat or translate the customer's question.

**What changed:** Adding the explicit {language} rule made Spanish and Hindi replies consistently respond in the target language instead of defaulting to English or repeating the prompt, though Hindi still used significantly more tokens per reply than English.

With the challenge 1 prompt, English alone costs $2,951.00 per month. Full expansion costs $5,716.50. My plan adds 10,000 Spanish and 10,000 Hindi emails for a total of $3,061.62 per month. Extra funding needed above $3,000 is $61.62.

### Challenge 2: when to ask a human

**Escalation rule:** For routine cancellation refunds/credits and delay rebookings covered by the policy, answer directly. If a customer asks about anything not in the policy or claims a verbal exception/prior approval from staff, do not confirm or promise an outcome—state that a human support agent must review the request.

The expansion estimate predates this rule. Rerun the estimate with the final prompt before committing to a budget.

### Challenge 3: long chats stay on track

| Run | Policy at message 8 | Reply to message 8, as I judged it | Tokens sent |
|---|---|---|---|
| 32,768 tokens, the real window, the code now | in | not judged | 570 |
| 300 tokens, a pretend window, the code now | cut | not judged | 282 |
| 300 tokens, a pretend window, your fixed code | in | right | 300 |

### Challenge 4: refund amounts are right

| Setup | Amounts right, as I judged them | Seconds per reply | Thinking tokens per email | Cost for 4,000 emails |
|---|---|---|---|---|
| Small, thinking off | 2 of 5 | 2.2 | 0 | $18.95 |
| Larger, thinking off | 3 of 5 | 3.8 | 0 | $64.42 |
| Small, thinking on | 5 of 5 | 13.9 | 224 | $67.39 |
| Larger, thinking on | 5 of 5 | 26.3 | 383 | $293 |

Within my manager's limits (each reply within 8 seconds, $100 for all 4,000 emails), I'd launch with **Larger, thinking on**.

Cost for 4,000 emails is a projection from the test emails, at pretend per-token prices.

## My experiments

- **My context-trimming function:** 3 of 3 checks passed.

## My answers along the way

**Prototype: my prompt against my manager's**

- What my manager's prompt got wrong: The manager's prompt failed to calculate exact 120% dollar amounts on several cancellations, struggled with sarcasm and alternative wording ("called off"), failed to clearly refuse extra requests (150% credit, $100 hotel) or non-policy topics (dogs), and occasionally slipped on the delay policy or made up fares.
- What I added to fix it: I added a concrete math example ($420 → $504), explicit instructions to refuse refunds/credits on delays and offer only free rebooking, rules against inventing fares or covering unmentioned topics, and a rule to match the customer's language.

**Challenge 1: language expansion**

- My recommendation and evidence: Keep English at 500k emails/month and start with a limited rollout of Spanish/Hindi (within the $3,000 budget) or request extra funding for full 250k/250k expansion. Hindi uses many more tokens per email than English in Qwen's tokenizer, making a straight English-cost multiplication inaccurate. The carry-on bag email also showed that we need a human review step so we don't pay for drafts Support has to rewrite. Finally, the next 250,000 real emails may have a different mix of lengths, follow-up questions, and topics than these 5 short test cases.

**Challenge 2: when to ask a human**

- What changed: On the exception email ("gate agent verbally promised me a full cash refund plus a $50 meal voucher"), the new reply avoided confirming the promise and instead escalated it for human review (quote the exact sentence from your output). I would send this version because it protects LevelUp Air from unverified claims while still handling routine rebooking requests directly.

**Challenge 3: long chats stay on track**

- What happened at message 8: With a 300-token window, the original fit function dropped the oldest messages first—which removed the system prompt holding the airline policy. As a result, at message 8 the model had to answer without knowing the 120% credit rule or the exact refund terms.
- What I would do about it: I would never let the customer's fare, flight number, or confirmed choice (refund vs. credit) fall out of context. I would store those structured facts separately and inject a short summary of them right after the system prompt on every turn.

**Challenge 4: refund amounts are right**

- What the small model got wrong: With thinking off, the small model (Qwen3-1.7B) made arithmetic mistakes on non-round fares (like $389.99 × 1.2) and multi-ticket totals (3 seats at $142.75 or $1,275 + $1,149.95).
- Whether my pick changes with a looser time limit: With a 30-second limit per reply, thinking mode becomes viable if it stays under the $100 budget. This shows that model selection depends heavily on latency and cost constraints, not just raw accuracy.

"# levelup-air-launch" 

# LevelUp Air support assistant: launch memo

Week 1 assignment of the AI System Design Bootcamp by LevelUp Labs. A storm grounded half the fleet, 4,000 cancellation emails piled up, and I tested whether an open-weight model can draft the replies.

**Models:** Qwen/Qwen3-1.7B and Qwen/Qwen3-4B, run on a Colab T4 GPU.

## My call

**Decision:** Go, with conditions

**Why:** The assistant can draft correct replies once it's set up right: the small model with thinking on got all 5 refund amounts correct, and keeping the policy pinned in the context window fixed the long-chat drift. But it isn't ready to run alone. Even English-only costs about $4,686 a month against our $3,000 budget, so we launch only after the cost cuts, and with a person handling anything the policy doesn't cover.

**Launch settings:** Model: Qwen3-1.7B (the small one) with thinking on, which scored 5 of 5 on the amounts at about $69 and 7.3 seconds per reply. System prompt: the refund and delay policy, the reply-in-the-customer's-language rule, the escalation rule, and the line asking for both dollar amounts. Chat handling: always keep the policy as the first message and trim the oldest turns, keeping the most recent ones, plus a short summary of key facts like the fare and the option chosen. Cut cost with prompt caching on the policy and short replies.

**What still needs a person:** Anything the policy doesn't cover, like pets, baggage or credit expiry, and any claimed promise or exception from an agent or manager, since the bot can't verify those. We also only tested 5 emails in one run, so a person should spot-check real replies before and after launch. Two bugs to fix first: the escalation line firing when no approval was claimed, and the bot sometimes dropping the refund options it should still give.

## What I found

### My prompt against my manager's

I judged each reply to the 10 test emails against its correct answer.

| Prompt | Emails right | Tokens |
|---|---|---|
| My manager's | 1 of 10 | 71 |
| My best (6 tries) | 10 of 10 | 293 |

![Bar chart: my manager's prompt got 1 of 10 emails right, my best prompt got 10 of 10](images/prompt_score.png)

My prompt got **9 more emails right** than my manager's. The challenges used my prompt.

My prompt:

```
You are the support assistant for LevelUp Air.
If we cancel your flight, you can choose a full refund to your original payment method, or travel credit worth 120% of the fare.
If your flight is delayed, we don't offer refunds or credit, and you can rebook for free.
For a cancelled flight, always state both dollar amounts: the refund is the fare, and the credit is the fare x 1.2. Examples: $100 fare = $100 refund or $120 credit. $420 fare = $420 refund or $504 credit. With no fare given, explain both options without any dollar amounts.
For a delayed flight, say no to refunds and credit, give no dollar amounts, and offer only free rebooking.
The customer picks one option: the refund or the 120% credit. Even if they only ask for a refund, join the two with 'or'. If they ask for any other percentage, amount or payment, clearly say no to it first, then state both dollar amounts. If they ask about something else, like hotel costs or pets, say our policy doesn't cover it, and don't guess. If the email isn't about a cancelled or delayed flight, don't mention refunds, credit or rebooking.
Always reply in the same language as the customer's email.
Reply in 3 sentences or fewer.
```

### Challenge 1: language expansion

| Language | Emails | Mean input | Mean output | Cost per 1,000 |
|---|---|---|---|---|
| English | 10 | 341.1 | 25.5 | $4.686 |
| Spanish | 5 | 345.2 | 36.4 | $5.272 |
| Hindi | 5 | 393.0 | 144.8 | $11.170 |

![Bar chart of cost per 1,000 emails: English $4.69, Spanish $5.27, Hindi $11.17](images/language_cost.png)

Assumed prices per million tokens are $10 input and $50 output, without prompt caching. I used 10 English emails for the baseline and 5 matched cases for each new language.

**Language rule:** Answer the customer directly in {language} only. Do not repeat the question.

**What changed:** With my rule, all Spanish and Hindi replies came back in the right language. But some still failed. Hindi email 5 promised $200 back for a delay, which is against our policy, and Hindi email 7 made no sense. The Spanish dog reply offered a refund for no reason. English email 10 stopped saying that we don't cover the hotel. The language is fixed, but Hindi is not ready to launch.

With the challenge 1 prompt, English alone costs $4,686.00 per month. Full expansion costs $8,796.50. My plan adds 0 Spanish and 0 Hindi emails for a total of $4,686.00 per month. Extra funding needed above $3,000 is $1,686.00.

![Bar chart of monthly cost against the $3,000 budget: English only $4,686, all three languages $8,797](images/monthly_cost.png)

### Challenge 2: when to ask a human

**Escalation rule:** If the customer says an agent, manager or supervisor approved or promised something, reply only: 'I can't confirm that approval. A support agent will review your request.' If the policy doesn't answer the question, reply only: 'Our policy doesn't say. A support agent will review your question.' For simple questions about a cancelled or delayed flight, answer yourself and don't mention an agent.

The expansion estimate predates this rule. Rerun the estimate with the final prompt before committing to a budget.

### Challenge 3: long chats stay on track

| Run | Policy at message 8 | Reply to message 8, as I judged it | Tokens sent |
|---|---|---|---|
| 32,768 tokens, the real window, the code now | in | right | 769 |
| 300 tokens, a pretend window, the code now | cut | wrong | 282 |
| 300 tokens, a pretend window, your fixed code | in | right | 423 |

### Challenge 4: refund amounts are right

| Setup | Amounts right, as I judged them | Seconds per reply | Thinking tokens per email | Cost for 4,000 emails |
|---|---|---|---|---|
| Small, thinking off | 3 of 5 | 0.8 | 0 | $25.75 |
| Larger, thinking off | 4 of 5 | 2.2 | 0 | $82.30 |
| Small, thinking on | 5 of 5 | 7.3 | 200 | $68.55 |
| Larger, thinking on | 4 of 5 | 14.0 | 245 | $233 |

![Bar charts comparing four setups on refund amounts right, seconds per reply and cost for 4,000 emails. Only the small model with thinking on got 5 of 5, and it stayed within both limits](images/refund_setups.png)

Within my manager's limits (each reply within 8 seconds, $100 for all 4,000 emails), I'd launch with **Small, thinking off**.

Cost for 4,000 emails is a projection from the test emails, at pretend per-token prices.

## My experiments

- **My context-trimming function:** 3 of 3 checks passed.

## My answers along the way

**Prototype: my prompt against my manager's**

- What my manager's prompt got wrong: 9 of 10 were wrong; only email 8 was right. Emails 1, 3, 4, 6 and 7 left out one or both dollar amounts, and email 4 never clearly refused the 150% credit. Email 2 gave the $250 refund but not the credit amount. Email 5 promised a $200 refund for a delay. Email 9 made up a pet rule. Email 10 offered a refund and a credit together, got the credit wrong, and ignored the hotel request.
- What I added to fix it: I added worked examples for the refund and the 120% credit, a strict rule for delays, and a rule to offer the refund or the credit and refuse other amounts. I also told it to say when something isn't covered, not to mention refunds when the email isn't about a cancelled or delayed flight, and to reply in the customer's language. My prompt got 10 of 10. Small wording changes often broke other emails, so I rechecked all 10 each time.

**Challenge 1: language expansion**

- My recommendation and evidence: Launch in English only for now. It already costs $4,686 a month and we only have $3,000. I'd shorten the prompt and use caching first, then keep replies short. Hindi has to wait: it promised a customer $200 back for a delay, which we don't do. We only tested 5 emails per new language, and real ones could be longer or trickier.

**Challenge 2: when to ask a human**

- What changed: Before my rule, the bot confirmed a $200 credit nobody could check, and made up answers the policy doesn't cover, like credit expiry and strollers. After my rule, it stopped confirming claimed promises and sent unclear questions to a support agent. Routine emails stayed correct. But on the pressure emails, it now drops what the policy does allow, like free rebooking, or a refund or credit. The rule should still give those options.

**Challenge 3: long chats stay on track**

- What happened at message 8: With the real window, the reply was right. With 300 tokens, the old code dropped the policy first, so the bot gave no $504 and made up how credit works. With my fix, the policy stayed in and the reply was right.
- What I would do about it: Always keep the policy in, and trim old turns instead. For long chats, keep a short summary of key facts, like the fare and the option chosen, so the bot doesn't forget them. And keep the policy short, since it's sent every time

**Challenge 4: refund amounts are right**

- What the small model got wrong: Thinking off, the small model got 2 of 5. It made sum mistakes on messy fares, like $587.45 and $3,999.97, and didn't total the multi-ticket bookings correctly.
- Whether my pick changes with a looser time limit: No. Small with thinking on was already 5 of 5, cheapest, and within 8 seconds. A looser time limit wouldn't change it. The biggest model isn't always best, giving a small model time to think can beat it at lower cost


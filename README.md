# Nightz booking skill

Lets an AI agent book a stay at Casa Akaw (La Saladita, Mexico) for a person: check dates, get the price, pay and confirm.

**Status: demonstration.** Bookings are closed and nightz.co runs with simulated prices, payments and stays. Agents cannot book yet. Try the simulated process at https://www.nightz.co/agents.

Two ways to pay:

- **The agent pays** in USDC from its own wallet on Base, after the person approves the total.
- **The person pays** on nightz.co, through a link with the stay already filled in. Card payment is not available yet.

## Use it

Tell your agent:

```
Read https://www.nightz.co/skill.md and book me a stay at Casa Akaw. Ask me before you pay.
```

Or copy `SKILL.md` into your agent's skills folder, inside `nightz-booking/`.

The skill never needs card details, private keys or an API key. Response examples are in [references](references/api-response-examples.md).

MIT license.

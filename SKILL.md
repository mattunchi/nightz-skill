---
name: nightz-booking
description: Book a stay at a Nightz property (Casa Akaw, La Saladita, Mexico) for a person, from choosing dates to the confirmed reservation. Use when someone wants to see free dates or prices at Casa Akaw, reserve nights, pay with the agent's own crypto wallet or have the person pay, or check an existing Nightz booking.
---

# Book a Nightz stay for a person

One token is one night at one property. To stay, you hold the dates, get the tokens you are missing, redeem ("burn") them and confirm. Redeemed nights cannot be cancelled or refunded.

- API: `https://nightz-api.onrender.com` (no API key)
- Site: `https://www.nightz.co`
- Network: Base, chain ID 8453

If the API does not answer or returns 503, bookings are closed. Tell the person and stop. Do not buy nights in the meantime.

## Rules

1. **Ask the person before paying and before burning.** Show property, dates, nights, guests, guest name, email and total in USDC. One clear yes can cover both, if it names that total. If the total goes up, ask again.
2. **Never ask for, accept or type card details, private keys or seed phrases.** If the person wants to pay, send them the link in step 3A.
3. **Hold before you pay. Never burn without a live hold.**
4. **Never burn twice for one stay.** If confirming fails, retry with the same transaction hash.
5. Use the addresses in this file. If the API returns a different token, sale or USDC address, stop and tell the person.
6. Nights are for staying. Do not present them as an investment or promise a resale price.

## 1. Ask what is missing

Arrival and departure dates, number of guests (1 or 2), full name as on the guest's ID, email, and who pays: the person or you, from your own wallet.

Minimum two nights. Arrival is tomorrow or later. Check-in 15:00, check-out 11:00. ID is required, and a security deposit may be requested on arrival.

Occupied dates, if you need to suggest others (up to 550 days):

```
GET /availability/calendar?property=TULUM03&from=2027-04-01&to=2027-05-01
```

`busy` ranges include the first date and exclude the last. `TULUM03` is Casa Akaw's internal code, kept for old records.

## 2. Get a quote

```
GET /agent/quote?property=akaw&from=2027-04-10&to=2027-04-13&guests=2&wallet=0xYOURS
```

Leave out `wallet` if the person pays. The quote reads live prices from Base and moves nothing. It returns `available`, `nightsToBuy`, `costUsdc` and two `options`. When an option has `ready: false`, tell the person what `blockers` says.

## 3A. The person pays

Send them `options.personPays.url`. It opens Nightz with the dates and guests filled in. They add their details and pay there.

Today they can pay with a crypto wallet. **Card payment is not available yet**: `methods.card` turns `true` when it is. You cannot see the result from here, so ask them to tell you when the confirmation arrives.

## 3B. You pay from your own wallet

You need a wallet on Base that signs messages the standard way (EIP-191). Smart contract wallets do not work yet. It needs USDC for the nights and a little ETH for network fees.

After the person says yes, follow `options.agentWallet.steps` in order. The hold lasts 30 minutes, so have everything ready first.

| Step | What you do |
|---|---|
| `hold` | Sign and POST the booking details. Keep `id` and `expiresAt`. |
| `approve` | Send the transaction. It allows the exact cost, no more. |
| `buy` | Send the transaction. |
| `burn` | Send it only if the hold has more than 2 minutes left. Save the hash as soon as you have it. Wait for 2 confirmations. |
| `confirm` | Sign and POST the same details plus `holdId` and `txHash`. |

`approve` and `buy` only appear when you are missing nights. Wait for each transaction to succeed before the next one. Transaction steps give you `to`, `data` and `value`, ready to send. Check that `to` is one of these:

| Contract | Address |
|---|---|
| USDC | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` |
| Casa Akaw sale | `0x40f26130b66C643EaCb1870fDE5c03185c75459d` |
| Casa Akaw token | `0x1D0b7B031f12F7171aa6b1D92684Fa3d899b3846` |

USDC has 6 decimals. The token has 2, so one night is 100 units.

### Sign a request

Every `request` step has a `sign` action. Sign this exact text with `signMessage`. The wallet is lowercase and the payload is the full JSON body with its keys in alphabetical order.

```
Nightz wallet authorization
Domain: nightz.co
Chain: 8453
Action: reservations.hold
Wallet: 0xabc…
Issued at: 1767225600000
Payload: {"email":"…","from":"2027-04-10","guests":2,"name":"…","nights":3,"property":"TULUM03","to":"2027-04-13","wallet":"0xabc…"}
```

```js
async function signed(wallet, action, body) {
  const issuedAt = String(Date.now());
  const payload = JSON.stringify(Object.fromEntries(Object.keys(body).sort().map((k) => [k, body[k]])));
  const message = `Nightz wallet authorization\nDomain: nightz.co\nChain: 8453\nAction: ${action}\nWallet: ${body.wallet}\nIssued at: ${issuedAt}\nPayload: ${payload}`;
  return {
    "Content-Type": "application/json",
    "X-Wallet-Issued-At": issuedAt,
    "X-Wallet-Signature": await wallet.signMessage(message),
  };
}
```

A signature lasts five minutes. Use the same `name`, `email`, dates and guests in `hold` and `confirm`.

## 4. Tell the person

The booking is done only when `POST /reservations` returns an `id` with `status: "Confirmed"`. Give them the booking ID, dates, guest name, amount paid and the burn transaction link: `https://basescan.org/tx/HASH`. Nightz also emails the guest.

To look up bookings later, sign `{"wallet":"0x…"}` with the action `reservations.read` and call `GET /agent/bookings/0x…` with the same headers.

## If something fails

| What happened | What to do |
|---|---|
| 409 on `hold` | The dates were taken, or this wallet already holds other dates. Offer new dates or wait 30 minutes. |
| 429 | Too many tries. Wait an hour. |
| You bought, but the hold ran out before the burn | The nights are still in your wallet. Get a new quote and hold again. |
| You burned and `confirm` returns 503 | Wait a minute and retry with the same `txHash`. |
| You burned and `confirm` returns 409 | Do not burn again. Give the person the transaction hash and the exact error so Nightz can fix it by hand. |

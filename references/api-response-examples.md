# Nightz API response examples

Shortened. Read live values from the API, not from this file.

## GET /agent/quote?property=akaw&from=2027-04-10&to=2027-04-13&guests=2&wallet=0x…

```json
{
  "property": "akaw",
  "from": "2027-04-10",
  "to": "2027-04-13",
  "nights": 3,
  "guests": 2,
  "available": true,
  "nightsOwned": 0,
  "nightsToBuy": 3,
  "purchases": [{ "from": "first-sale", "nights": 3, "costUsdc": "240.0" }],
  "costUsdc": "240.0",
  "maxCostUsdc": "240.0",
  "sale": { "open": true, "nightsLeft": 1000 },
  "options": {
    "agentWallet": {
      "ready": true,
      "blockers": [],
      "askPersonBefore": ["buy", "buy-market", "burn"],
      "steps": [
        { "type": "request", "name": "hold", "method": "POST", "url": "https://nightz-api.onrender.com/reservation-holds", "sign": "reservations.hold", "body": { "…": "…" } },
        { "type": "transaction", "name": "approve", "chainId": 8453, "to": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913", "data": "0x…", "value": "0" },
        { "type": "transaction", "name": "buy", "chainId": 8453, "to": "0x40f26130b66C643EaCb1870fDE5c03185c75459d", "data": "0x…", "value": "0" },
        { "type": "transaction", "name": "burn", "chainId": 8453, "to": "0x1D0b7B031f12F7171aa6b1D92684Fa3d899b3846", "data": "0x…", "value": "0", "waitConfirmations": 2 },
        { "type": "request", "name": "confirm", "method": "POST", "url": "https://nightz-api.onrender.com/reservations", "sign": "reservations.create", "body": { "…": "…" } }
      ]
    },
    "personPays": {
      "url": "https://www.nightz.co/book?property=TULUM03&from=2027-04-10&to=2027-04-13&guests=2",
      "ready": true,
      "blockers": [],
      "methods": { "wallet": true, "card": false }
    }
  }
}
```

## GET /availability/calendar?property=TULUM03&from=2027-04-01&to=2027-05-01

```json
{ "property": "TULUM03", "from": "2027-04-01", "to": "2027-05-01", "busy": [{ "from": "2027-04-10", "to": "2027-04-12" }] }
```

## POST /reservation-holds (201)

```json
{ "id": "<holdId>", "expiresAt": "2027-04-01T18:30:00.000Z" }
```

## POST /reservations (201, or 200 when you retry the same one)

```json
{ "id": "<bookingId>", "property": "Casa Akaw", "wallet": "0x…", "from": "2027-04-10", "to": "2027-04-13", "nights": 3, "guests": 2, "status": "Confirmed", "name": "…", "email": "…", "txHash": "0x…" }
```

## Errors

```json
{ "error": "These dates are no longer available" }
```

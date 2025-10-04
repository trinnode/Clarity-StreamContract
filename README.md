# STX Streaming Wallet

I built this to drip Stacks (STX) safely from one person to another. It feels like how we do ajo/esusu back home, just automated on the blockchain.

## What the contract does
- Sender locks STX inside the contract.
- Receiver earns small pieces every block and can cash out what has accrued.
- Sender can top up the pot or pull back whatever is left when the schedule ends.
- Both sides can agree to tweak the plan if they sign the same message.

All of this runs in `contracts/stream.clar` using Clarity.

## Local setup
```bash
pnpm install
clarinet check
pnpm test
```

- `clarinet check` makes sure the contract compiles.
- `pnpm test` runs the TypeScript tests in `tests/stream.test.ts` against the Clarinet simulator.

## How I picture people using it
- Employer streaming monthly salary so staff can draw cash anytime.
- Parents drip feeding pocket money to kids without giving everything at once.
- Vendors paying data or airtime for customers little by little.

## Credits
Project started during the LearnWeb3 Stacks track.

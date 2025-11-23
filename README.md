## agentsunday (Lucid Agents)

This agent runs on the `@lucid-agents/*` stack (Hono adapter, payments, Ax LLM helper) with Bun.

### Quick start
*note from boat:*
1. from your command line, do `git checkout boat/update-packages`
2. then, `bun install`
3. then take a look at the different environment variables that I set. You'll want exactly that file, but with the last two filled in in railway
4. then, you can test it locally. Run `bun run dev` in one terminal. When that is running, in a new terminal, run `bun run test:agent`
5. this test is actually a paid one - itll use base funds etc. but its nice to have it local to verify on mainnet
6. On railway, you can select a branch for the build, or you can merge this into main, and build off it. etc
7. Next steps: inside the agent loop, it currently tells it to generate a topic, and then the next call is to expand on said topics. That loop of this>then>then> is where you will start to set up custom actions, logic, context, instructions, all that.

cheers

The dev command runs Bun in watch mode and serves at `http://localhost:8787`.

### Entrypoints

- `brainstorm` – paid; input `{ topic: string }`; returns summary + 3 ideas. Uses Ax LLM when `OPENAI_API_KEY` is real; otherwise returns the deterministic fallback.

### Environment

- `OPENAI_API_KEY` – real key required to reach OpenAI; leave blank to force the fallback output.
- `PRIVATE_KEY` – used for x402 signing.
- `PAYMENTS_RECEIVABLE_ADDRESS` (or legacy `PAY_TO`) – pay-to address.
- `NETWORK` – e.g., `base` (default).
- `FACILITATOR_URL` – defaults to `https://facilitator.daydreams.systems`.
- `PORT`, `API_BASE_URL` – HTTP config.

See `.env.example` for all fields.

### Scripts

- `bun run dev` – start hot-reload server.
- `bun run start` – start once.
- `bun run agent` – run the agent module directly.
- `bun run typecheck` – TypeScript check.
- `bun run test:agent` – local paid-call test harness (see below).

### Testing the paid flow locally

```sh
CLIENT_PRIVATE_KEY=0xyourkey \
OPENAI_API_KEY=sk-... \
bun run test:agent
```

The script starts the server if needed, reads `brainstorm` pricing from the manifest, then calls `/entrypoints/brainstorm/invoke` with an x402-enabled fetch so the 0.03 price is honored. Override defaults with `AGENT_URL` and `TEST_TOPIC`. Leaving `OPENAI_API_KEY` blank returns the fallback summary/ideas.

Note: `AGENT_URL` must be reachable (e.g., `http://localhost:8787`). If you’re binding the server to `0.0.0.0`, still use `localhost` for client calls.

### Project structure

- `src/agent.ts` – agent runtime, entrypoints, Ax LLM wiring, payments config.
- `src/index.ts` – Bun server bootstrap.
- `scripts/test-agent.ts` – paid-flow smoke test.

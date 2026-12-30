<p align="center"><img src="pfp-heads.svg" alt="anontzi" width="700" /></p>

<div align="center">

### anontzi · Brainblox research

We are the small team behind **[Brainblox](https://brainblox.world)**. We research post-quantum signing on Solana and ship what we learn as open source: a block world you walk inside an AI model stored on chain, and the post-quantum tools around it.

[brainblox.world](https://brainblox.world) · [Docs](https://docs.brainblox.world) · [X @brainbloxsol](https://x.com/brainbloxsol) · [npm](https://www.npmjs.com/package/brainblox-openrelay) · [Hugging Face](https://huggingface.co/brainblox)

</div>

---

### What we're working on

- **Q404 Spark**: our own chat model, 10.4 million parameters, trained from scratch. 20 MB, runs on your device with the internet off. On Solana mainnet as 28,928 pieces ([manifest](https://solscan.io/tx/4DBidzepqGgMdAo9KCSnyTz3a32T6oXzKRNikyQCPNecj9nG1n4iwQm83QaqkjH6y9MHF522hJUjj4gS8JQ6Jfoq)). Get it on [Ollama](https://ollama.com/brainblox/q404-spark) · [Hugging Face](https://huggingface.co/brainblox/q404-spark) · [npm](https://www.npmjs.com/package/q404-spark) (`ollama run brainblox/q404-spark`).
- **Brainblox game**: walk through every byte of Q404 Spark as blocks, each linked to its mainnet transaction. Qwen and SmolLM2, stored on Solana's post-quantum Edgenet, run from the terminal. Players sign in with their own ML-DSA-44 key.
- **Q404-0.1**: our own tiny model that turns a chat message into a signed swap order, offline. Players can teach it from inside the game (Teach Q404), and each version ships its dataset on Solana mainnet. Also on [Hugging Face](https://huggingface.co/brainblox/q404) and npm (`brainblox-q404`).
- **BloxVault**: live on Solana mainnet, a vault only your ML-DSA-44 key can move. Orders are signed offline, posted to an open yard and executed by anyone, and the program checks every signature itself. Verified build, open source, SDK on npm, usable by anyone in the bunker.
- **BloxVault v2 bounty**: every order needs two signatures, the wallet's and an ML-DSA-44 key's, and the wallet's private key is published. The program is final (upgrade authority revoked), its rules are modelled in Lean, and 10 SOL sits in the vault for whoever can move it without the second key: [brainblox.world/bounty](https://brainblox.world/bounty). A second bounty vault holds TAO.
- **Card hunt** (live until 2 January 2027, 13:26 UTC): 20 real graded trading cards held as NFTs on Solana, hidden in the game. Collect the letters B R A I N B L O X of a card to win it. Holding 1.5M $BBLX is required, and there is no wallet connect. The escrow contract is on mainnet and not audited.
- **BloxVault v3** (in progress): the same two-signature gate opened to other Solana programs, starting with Percolator perps. Tested locally, not deployed: [brainblox-perps](https://github.com/anontzi/brainblox-perps).
- **The bunker**: an offline app to build and sign orders, going online only to sync.
- **CHECK**: an in-game terminal that clones a GitHub repo and checks it locally (Lean 4 proofs and Rust), with the AI explaining the errors offline.
- **Brainblox for Minecraft**: the same model as a Minecraft-style map with AI chat in the game.
- **Research**: we measure what post-quantum signatures cost on Solana in real mainnet transactions and share it. Our numbers on transaction size went to SIMD-0742 in [discussion #795](https://github.com/solana-foundation/solana-improvement-documents/discussions/795), and we passed all 10 Solana Quantum Readiness Challenges.

### Repos

| Repo | What it is |
|---|---|
| [brainblox](https://github.com/anontzi/brainblox) | The game and brainblox.world. Every byte of an AI model is a block, every piece is a transaction signed with ML-DSA-44. Runs in the browser or terminal, chat works offline. |
| [brainblox-openrelay](https://github.com/anontzi/brainblox-openrelay) | BloxVault: the Solana program, SDK (`npm install brainblox-openrelay`) and relayer. Post-quantum vaults, orders signed offline, executed by anyone. |
| [bloxvault-bounty](https://github.com/anontzi/bloxvault-bounty) | BloxVault v2: the program that needs two signatures (Ed25519 and ML-DSA-44), the SDK, 70 tests, a Lean model of its rules, and the open 10 SOL bounty. |
| [brainblox-perps](https://github.com/anontzi/brainblox-perps) | Experiment: Percolator perps through vault v3, and a second vault written in Lean. Not audited, not deployed. |
| [brainblox-nfthunt](https://github.com/anontzi/brainblox-nfthunt) | The Card hunt: the Solana escrow program that holds the card NFTs, the hunt server and a Lean model of the on-chain rules. |
| [brainblox-docs](https://github.com/anontzi/brainblox-docs) | The docs at docs.brainblox.world. |
| [brainblox-lean](https://github.com/anontzi/brainblox-lean) | Give it a GitHub link and your own computer checks the code: Lean 4 proofs with Lean, Rust with cargo check. The engine behind the CHECK terminal. |
| [brainblox-minecraft](https://github.com/anontzi/brainblox-minecraft) | A Minecraft-style world built from the bytes of a real AI model. One block = one byte. Not an official Minecraft product. |
| [brainblox-bunker](https://github.com/anontzi/brainblox-bunker) | The bunker: build and sign orders offline with your ML-DSA-44 key, go online only to sync. |

### Stack

Rust (pinocchio) · Solana · ML-DSA-44 · JavaScript / Node · Three.js · llama.cpp / wllama · Python · Java (Fabric) · Lean 4 · VitePress

<sub>Issues and pull requests are welcome on every repo.</sub>

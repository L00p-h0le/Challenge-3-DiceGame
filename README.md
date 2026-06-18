# Challenge 3: Dice Game 🎲

This is my solution for [Speedrun Ethereum Challenge 3: Dice Game](https://speedrunethereum.com/challenge/dice-game).

In this challenge, I learned about on-chain pseudo-randomness and why relying on `block.prevrandao` (formerly `block.difficulty`) is exploitable. I created a `RiggedRoll` contract that predicts the outcome of the `DiceGame` contract and only rolls when it is guaranteed to win.

## Features
- Interactive Next.js frontend using Scaffold-ETH 2.
- Exploit contract (`RiggedRoll`) that computes the winning condition before executing the roll.
- Demonstrates why external oracles like Chainlink VRF are necessary for secure randomness.

## Quickstart
```bash
yarn install
yarn chain
yarn deploy
yarn start
```

Built with 🏗️ [Scaffold-ETH 2](https://scaffoldeth.io/)
# Lattice — funding & balances (Arbitrum One)

![Network](https://img.shields.io/badge/Network-Arbitrum%20One-28A0F0)
![Stage](https://img.shields.io/badge/Stage-Private%20mainnet%20test-blue)
![Wallet model](https://img.shields.io/badge/Wallet-Single%20EOA%20(dev)-lightgrey)

Keeping one place to see **what money sits where** and **what burns vs locks** for Lattice (solver mesh + on-chain settlement).

---

## 1. Two “currencies” of cost

| Kind | Asset | Typical use |
|------|--------|-------------|
| **Gas** | ETH | Deploy, `register`, every `settle`, `approve`, RPC reads |
| **Intent notional** | USDC (or other ERC-20) | User’s swap size; **pulled only on successful `settle`** (after allowance) |

**Solver stake** is **ETH locked** in `SolverRegistry` — not spent on gas; returned on `deregister()` if rules allow.

---

## 2. Single-wallet dev setup (deployer = solver = user)

Same private key is fine for **private testing**. Risk: one hot key holds stake + approvals + inventory.

| Role | On-chain responsibility | ETH (approx.) | Tokens |
|------|-------------------------|---------------|--------|
| **Deployer** | `forge script … DeployAll` (2 contracts) | **~0.0002–0.001 ETH** on Arbitrum One (dry-run ~4.3M gas × low gwei; see `forge script` estimate) | — |
| **Solver** | Tier-0 `register` + future `settle` txs | **≥ 0.06 ETH** recommended: **0.05 ETH** stake + buffer for gas | Optional WETH to test inventory paths |
| **User** | `approve` + balance for `inputAmount` each intent | Small ETH for **my own** `approve` if same key | **USDC** for swap size |

**Comfort buffer (one key):** keep **~0.15–0.25 ETH** on Arbitrum One for deploy + register + dozens of test settles without topping up.

<!-- *Replace rough ETH with your wallet’s `cast balance` before a demo.* -->

---

## 3. Staking (solver) — tier 0

| Item | Contract constant | Notes |
|------|-------------------|--------|
| **Tier 0 min stake** | `TIER0_MIN_STAKE` = **0.05 ETH** | Sent with `register(peerId, 0)` — **locked**, not burned |
| **Tier 1** | **0.5 ETH** + fill history | Skip for early mainnet tests |

![Stake](https://img.shields.io/badge/Stake-0.05%20ETH%20(tier%200)-success)

---

## 4. Per-intent economics (user side)

1. **Approve** settlement contract (cap = max willing to risk on that key 🙂).

   ```bash
   export USDC_ARB=0xaf88d065e77c8cC2239327C5EDb3A432268e5831
   cast send "$USDC_ARB" \
     "approve(address,uint256)" \
     "$SETTLEMENT_CONTRACT_ADDRESS" \
     20000000 \
     --rpc-url "$ARB_MAINNET_RPC" \
     --private-key "$PRIVATE_KEY"
   ```

   `20000000` = **20 USDC** (6 decimals). Using a **finite** cap for sustainable testing.

2. **Intent `inputAmount`** — e.g. `1000000` = **1 USDC** per demo (from `run-user.js` defaults pattern).

3. **`settle` gas** — paid by **whoever submits** the tx (usually solver with `AUTO_SETTLE=true`). Same wallet ⇒ same ETH pot.

---

## 5. Reference: Sepolia `settle` gas (from live run)

Example tx: [Arbitrum Sepolia `0xf21999…`](https://sepolia.arbiscan.io/tx/0xf219992c52541341546e3f1e7267ef7a7e7282ec8db99813445a7c565598e26e)

| Field | Log / chain (indicative) |
|-------|--------------------------|
| **Gas estimate** (client) | ~124k |
| **Gas used** | **115,488** |
| **Chain** | Arbitrum Sepolia `421614` |

<!-- Arbitrum **One** `settle` gas will be in the **same ballpark** (not identical); use Arbiscan after first mainnet settle to update this table. -->

---
<!--
## 6. Latency / infra bench (optional, not wallet balance)

`scripts/bench-latency.js` measures **QuoterV2** and optional **RFQ dial** latency — used to decide if on-chain quotes fit the **~80 ms** auction budget, not for ETH accounting.

```bash
# Point RPC at the chain you’re benchmarking (env name is legacy: ARB_SEPOLIA_RPC)
ARB_SEPOLIA_RPC="$ARB_MAINNET_RPC" node scripts/bench-latency.js
```

**Gates (from script):** Quoter p95 ≤ ~25 ms → default-on in hot path; RFQ dial p95 vs 60 ms WebSocket budget.

**Mesh demo note:** multi-node logs may show **auction close ≫ 80 ms** when RFQ/mesh timing dominates — distinguish **protocol constant** vs **measured wall clock** in investor decks.

-->

## 6. Checklist

| Question | Healthy answer |
|----------|----------------|
| Where is stake? | `SolverRegistry` — view on Arbiscan |
| Where is user risk? | **Allowance + balance** on input token to **settlement** only |
| What if we pause? | `IntentSettlement.pause()` — blocks new `settle`; plan gas for `unpause` |
| Mainnet vs Sepolia | Same flow; **token addresses and pools** must match chain (`run-solver` pool list must be mainnet for real swaps) |

---
<!--
## 8. Quick balance tab (copy before / after test day)

| Wallet / purpose | ETH (Arbitrum One) | USDC |
|------------------|-------------------|------|
| Before deploy | ______ | — |
| After deploy | ______ | — |
| After `register` (tier 0) | ______ (stake locked **0.05**) | — |
| After `approve` | ______ | allowance cap ______ |
| After N settles | ______ | remaining ______ |

-->
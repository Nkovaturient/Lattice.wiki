# Lattice — funding & balances (Arbitrum One)

![Network](https://img.shields.io/badge/Network-Arbitrum%20One-28A0F0)
![Snapshot](https://img.shields.io/badge/Snapshot-2026--11--09%2007%3A39%20UTC-blue)
![Settles](https://img.shields.io/badge/Settles-1-success)
![Gas burned](https://img.shields.io/badge/Gas%20burned-0.00006535%20ETH-lightgrey)
![Stake locked](https://img.shields.io/badge/Stake%20locked-0.10%20ETH-orange)

<img width="1574" height="687" alt="l1" src="https://github.com/user-attachments/assets/85783e70-6bce-4279-8308-4c5770a9aff5" />


Measured from chain. Block `521775449` (deploy) through `522609982`. USD is approximate: ETH **$2,235.77** (CoinGecko, 2026-11-06); WETH marked at that price; USDC at $1.

| Bucket | Amount | Approx USD | Where it sits |
|---|---:|---:|---|
| Burned gas | 0.00006535 ETH | $0.15 | Paid. Not returned. |
| Locked stake | 0.10 ETH | $223.58 | `SolverRegistry`. Returned by `deregister()` then `withdraw()`. |
| Swap inventory | 1 USDC → 0.00044891 WETH | ~$1.00 of tokens | User and winning solver. Not a protocol fee. |

## Wallets

| Role | Address |
|---|---|
| Deployer | [`0x1Bf9…558fC`](https://arbiscan.io/address/0x1Bf95a7322D3B207A5a6f1beed9dD2C8145558fC) |
| Solver 1 (won the settle) | [`0x9D48…D0f8`](https://arbiscan.io/address/0x9D48b65Bb45f144CBC5662Fd3Fd011659371D0f8) |
| Solver 2 (registered, no settle) | [`0xbbB6…5475`](https://arbiscan.io/address/0xbbB6F72686D2a3f7Bc89761600d4CBA102855475) |
| User | [`0xD2a7…9124`](https://arbiscan.io/address/0xD2a77278672a319781383a4607be1411AF599124) |
| Treasury (Safe) | [`0x3404…Dd6f`](https://arbiscan.io/address/0x3404F333B92DD849819F3C03e0eF18ec1035Dd6f) |

| Contract | Address |
|---|---|
| `SolverRegistry` | [`0x469e…826d`](https://arbiscan.io/address/0x469e747e4bEe661989DC7b1C988E0fBC87d5826d) |
| `IntentSettlement` | [`0xdaB6…5025`](https://arbiscan.io/address/0xdaB66B53c1041Ac60cD238beAe885f8741415025) |

## Transactions

All six succeeded. Fee = `gasUsed × effectiveGasPrice`.

| Time (UTC) | Action | Payer | Gas used | ETH fee | Approx USD | Tx |
|---|---|---|---:|---:|---:|---|
| 2026-11-06 11:29:26 | Deploy `SolverRegistry` | Deployer | 1,160,973 | 0.00002324 | $0.0520 | [`0x2af3…2a6c`](https://arbiscan.io/tx/0x2af334c001a0e2166651427f0b40876571145adbd198d768defafaf670f82a6c) |
| 2026-11-06 11:29:27 | Deploy `IntentSettlement` | Deployer | 1,404,059 | 0.00002815 | $0.0629 | [`0xfdd5…198c`](https://arbiscan.io/tx/0xfdd53f3533059fce9ba42e66a954f78cdd43d9899fa705873d73b35dae5d198c) |
| 2026-11-06 14:15:23 | `register` tier 0, value 0.05 ETH | Solver 1 | 164,720 | 0.00000330 | $0.0074 | [`0x120a…a6eb`](https://arbiscan.io/tx/0x120ad406b898731c3c67fdc62eb6a7810efd79f3fe87ce33c0570c36afd0a6eb) |
| 2026-11-06 14:16:21 | `register` tier 0, value 0.05 ETH | Solver 2 | 164,720 | 0.00000329 | $0.0074 | [`0xe4a2…2a70`](https://arbiscan.io/tx/0xe4a2ef1d3b3ac63384ab7dc8fab25958b426ea8c0d59172a96aecc08a12f2a70) |
| 2026-11-06 14:43:48 | USDC `approve` 2 USDC | User | 55,437 | 0.00000111 | $0.0025 | [`0x0874…865f`](https://arbiscan.io/tx/0x0874038f276cfe064351ffc069b273e0dd76f47b443b4a542efe5684a000865f) |
| 2026-11-06 15:19:04 | `settle` | Solver 1 | 312,605 | 0.00000626 | $0.0140 | [`0x66fd…b4f1`](https://arbiscan.io/tx/0x66fdef7cb26c6e2f603b4590c3776854b1b5ec45e3a7c4e57f18322ce12cb4f1#statechange) |
| | **Burned gas** | | | **0.00006535** | **$0.1461** | |

The 0.05 ETH on each register is the locked stake, not part of the burned-gas total.

## Settle `0x66fd…b4f1`

| Field | Value |
|---|---|
| User in | 1.000000 USDC |
| Uniswap out | 0.000448937225 WETH |
| Signed bid (derived) | 0.000448488288 WETH |
| Surplus over the bid | 0.000000448937 WETH ≈ $0.0010 |
| Solver fee, 5% of surplus | 0.000000022447 WETH ≈ $0.00005 |
| User received | 0.000448914778 WETH ≈ $1.004 |
| Solver 1 fills | 1 |
| User nonce after | 1 |

## Balances at snapshot

These are holdings, not costs.

| Place | Balance |
|---|---|
| `SolverRegistry` ETH | 0.10 ETH (0.05 + 0.05). `pendingWithdrawals` = 0 for both solvers. |
| Solver 1 WETH | 0.000000022447 WETH (the settle fee; still there) |
| Solver 2 | Stake 0.05 ETH. Fills 0. |
| User USDC | 9.000000 USDC. Allowance left: 1.000000 USDC. |
| User WETH | 0.000448914778 WETH |
| Treasury ETH | 0 |

Deployer nonces 0–4 are earlier transfers and are not Lattice contract calls, so they are not in the table. No `deregister`, no `withdraw`, and no second `settle` in this block range.
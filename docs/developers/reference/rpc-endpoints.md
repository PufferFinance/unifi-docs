---
title: Network & RPC Endpoints
slug: /developers/rollup/reference/rpc-endpoints
---

## Puffer UniFi Testnet

You can find access information to Puffer UniFi Testnet RPC below:

| Parameter          | Value                                    |
|--------------------|------------------------------------------|
| Network Name       | `Puffer UniFi Testnet`                   |
| Chain ID           | `396776559`                              |
| Currency Symbol    | ETH                                      |
| Block Explorer     | https://testnet-sepolia-unifi-explorer.puffer.fi/ |
| RPC URL            | https://testnet-sepolia-unifi-rpc.puffer.fi/ |
| WebSocket URL      | wss://testnet-sepolia-unifi-rpc.puffer.fi/ws |
| Explorer API (contract verification) | https://testnet-sepolia-unifi-explorer.puffer.fi/api |
| Bridge             | https://testnet-sepolia-unifi-bridge.puffer.fi/ |
| Faucet             | https://testnet-sepolia-unifi-faucet.puffer.fi/ |
| Contract Addresses | See [here](./contract-addresses.md#sepolia-testnet) |

Puffer UniFi Testnet settles to the **Sepolia** L1 testnet (chain ID `11155111`). You can also get ETH on the
testnet by taking Sepolia ETH from a public Sepolia faucet and moving it over the
[bridge](../getting-started/bridge-ui.md).

:::info
Transactions are **preconfirmed** by the gateway before they are sealed into a block, so a receipt is
available in well under a second. This changes what some standard RPC methods return during the
preconfirmation window — see
[Preconfirmation RPC Semantics](./preconfirmation-rpc-semantics.md) before you build against this endpoint.
:::

## Running your own endpoint

The public endpoint above is a follower node, and you can run the same thing yourself — it serves
preconfirmed state, needs no key and no registration. See
[Deploy a Follower Node](../node-operators/follower-node.md).

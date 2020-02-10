<!-- TOC -->

- [1. Overview](#1-overview)
- [2. Guide](#2-guide)
  - [2.1. Full Node](#21-full-node)
    - [2.1.1. Run a Full Node (Mandala)](#211-run-a-full-node-mandala)
      - [2.1.1.1. Using Docker](#2111-using-docker)
  - [2.2. Proof-of-Liveness (PoL) Node](#22-proof-of-liveness-pol-node)

<!-- /TOC -->

# 1. Overview
Here is a guide to set up a node and ways to participate in the Acala Network.

# 2. Guide

## 2.1. Full Node
Mandala Test Network is a risk-free and value-free playground, purely for testing out functionalities and "explosive" experiments. There is no network value nor rewards. However you are welcome to run a node and join the network, to try it out, prepare for Karura Network (that will join Kusama with network value) and Acala Mainnet, or just for the love of it. 

### 2.1.1. Run a Full Node (Mandala)

#### 2.1.1.1. Using Docker
If you have docker installed, you can use it to start your node without needing to build from the code. Here is the command

```
docker run -d -p 30333:30333 -p 9933:9933 -p 9944:9944 -v node-data:/acala/data acala/acala-node:latest --chain mandala --base-path=/acala/data/01-001 --name "Name on Telemetry"
```

## 2.2. Proof-of-Liveness (PoL) Node 
PoL Nodes provide liveness to the Acala Network - it keeps the Acala Network running, performs the Collator's duty of producing blocks for Relay chain to verify, and holds other maintenance duties such as running the oracle operator, and various Off-chain Workers to services.   

[More details coming soon]
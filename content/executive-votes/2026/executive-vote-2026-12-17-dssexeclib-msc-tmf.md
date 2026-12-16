---
title: Template - [Executive Vote] Upgrade DssExecLib to v0.1.0, Monthly Settlement Cycle for November 2026, Treasury Management Function Execution, Non-Allocating Agent SubProxy Funds Return, stUSDS BEAM Parameter Updates, Safe Harbor Agreement Update, Prime Agent Proxy Spells - December 17, 2026
summary: Upgrade DssExecLib to v0.1.0 and enable direct USDS payments from the Surplus Buffer, execute the Monthly Settlement Cycle and Treasury Management Function for November 2026, return non-allocating agents' SubProxy funds, including Genesis Capital, to the Surplus Buffer, adjust stUSDS BEAM parameters, update the Safe Harbor Agreement, and whitelist Prime Agent proxy spells for Spark and Grove.
date: 2026-12-17T00:00:00.000Z
address: "$spell_address"
---

# [Executive Proposal] Upgrade DssExecLib to v0.1.0, Monthly Settlement Cycle for November 2026, Treasury Management Function Execution, Genesis Capital Return, stUSDS BEAM Parameter Updates, Safe Harbor Agreement Update, Prime Agent Proxy Spells - December 17, 2026

The Core Facilitator, Dewiz, and Sidestream have placed an executive proposal into the voting system. SKY holders should vote for this proposal if they support the following alterations to the Sky Protocol.

If you are new to voting in the Sky Protocol, please see the [voting guide](https://manual.makerdao.com/governance/voting-in-makerdao/on-chain-governance) to learn how voting works.

---

## Executive Summary

If this executive proposal passes, the following **actions** will occur within the Sky Protocol:

- The Core Spell will use DssExecLib v0.1.0 and enable direct USDS payments from the Surplus Buffer through a one-time Vat permission for UsdsJoin.
- The Monthly Settlement Cycle for November 2026 will be executed.
- The Treasury Management Function will be executed, including the transfer to the Core Council Buffer, burning SKY from the Pause Proxy balance, updating LSSKY->SKY staking rewards, and shortening the Smart Burn Engine and LSSKY->USDS rewards cycles.
- Approximately 50.3 million USDS held in non-allocating agent SubProxies, including Genesis Capital, will be returned to the Surplus Buffer.
- stUSDS BEAM rate-setter parameters will be updated.
- The Safe Harbor Agreement will be updated.
- Prime Agent proxy spells for Spark and Grove will be whitelisted in their respective StarGuard modules.

**Voting for this executive proposal will place your SKY in support of the actions outlined above.**

Unless otherwise noted, the actions listed above are subject to the [GSM Pause Delay](https://sky-atlas.io/#3c9545d9-775f-4149-88bf-7d297b5302c6). This means that if this executive proposal passes, the changes and additions listed above will only become active in the Sky Protocol after the GSM Pause Delay has expired. The GSM Pause Delay is currently set to [**48 hours**](https://sky-atlas.io/#db442d8a-8d98-47a2-b162-01c2adc22b67).

This executive proposal includes an office-hours modifier that means that it **can only be executed between 14:00 and 21:00 UTC, Monday - Friday**.

If this executive proposal does not pass within 30 days, then it will expire and can no longer have any effect on the Sky Protocol.

---

## Proposal Details

### Upgrade DssExecLib to v0.1.0

- **Authorization**: [Core Facilitator Approval](https://forum.skyeco.com/t/technical-scope-of-the-dssexeclib-v0-1-0-upgrade/28428/5)
- **Proposal**: [Technical Scope](https://forum.skyeco.com/t/technical-scope-of-the-dssexeclib-v0-1-0-upgrade/28428)

If this executive proposal passes, then the Core Spell will use [DssExecLib v0.1.0](https://etherscan.io/address/0x99933a7b2982Ea2ad3d7e9027Cd034197aA562C2). The spell will also make a one-time call to `DssExecLib.delegateVat(DssExecLib.usdsJoin())`, which permits [`USDS_JOIN`](https://etherscan.io/address/0x3C0f895007CA717Aa01c8693e59DF1e8C3777FEB) to move the [Pause Proxy](https://etherscan.io/address/0xBE8E3e3618f7474F8cB1d074A26afFef007E98FB)'s internal balance in [`MCD_VAT`](https://etherscan.io/address/0x35D1b3F3D7966A1DFe207aa4514C12a259A0492B). This permission is required for the library to send USDS payments directly from the Surplus Buffer and does not need to be repeated in future spells.

### Monthly Settlement Cycle for November 2026

- **Authorization**: [Sky Atlas](https://sky-atlas.io/#6f8d5065-d6ff-4add-9a28-eadeffa7ed1a)
- **Proposal**: [MSC #15 - Settlement Summary (November 2026)](https://forum.skyeco.com/t/msc-15-settlement-summary-november-2026/28596)

If this executive proposal passes, then the Monthly Settlement Cycle for November 2026 will be executed through the following actions:

#### Spark

- Mint **11,301,039 USDS** debt in `ALLOCATOR-SPARK-A` and transfer the amount to the Surplus Buffer.
- Send **2,042,585 USDS** from the Surplus Buffer to the [`SPARK_SUBPROXY`](https://etherscan.io/address/0x3300f198988e4C9C63F75dF86De36421f06af8c4).

#### Grove

- Mint **6,611,941 USDS** debt in `ALLOCATOR-BLOOM-A` and transfer the amount to the Surplus Buffer.
- Send **2,024,753 USDS** from the Surplus Buffer to the [`GROVE_SUBPROXY`](https://etherscan.io/address/0x1369f7b2b38c76B6478c0f0E66D94923421891Ba).

#### Obex

- Mint **1,446,925 USDS** debt in `ALLOCATOR-OBEX-A` and transfer the amount to the Surplus Buffer.
- Send **423,662 USDS** from the Surplus Buffer to the [`OBEX_SUBPROXY`](https://etherscan.io/address/0x8be042581f581E3620e29F213EA8b94afA1C8071).

#### Skybase

- Send **127,474 USDS** from the Surplus Buffer to the [`SKYBASE_SUBPROXY`](https://etherscan.io/address/0x08978E3700859E476201c1D7438B3427e3C81140).

#### Osero

- Mint **50,689 USDS** debt in `ALLOCATOR-PRYSM-A` and transfer the amount to the Surplus Buffer.
- Send **35,295 USDS** from the Surplus Buffer to the [`OSERO_SUBPROXY`](https://etherscan.io/address/0x24fdcd3bFA5C2553e05B2f9AD0365EBC296278D3).

### Treasury Management Function

- **Authorization**: [Sky Atlas](https://sky-atlas.io/#f67a5780-11d5-4014-8254-795080c77133)
- **Proposal**: [Treasury Management Function (TMF) Configurations](https://forum.skyeco.com/t/treasury-management-function-tmf-configurations/28153/13)

If this executive proposal passes, then the Treasury Management Function will be executed through the following actions:

- Transfer **4,055,326 USDS** from the Surplus Buffer to the [Core Council Buffer](https://etherscan.io/address/0x210CFcF53d1f9648C1c4dcaEE677f0Cb06914364). This combines **2,027,663 USDS** allocated to the Core Council and **2,027,663 USDS** allocated to the Fortification Foundation.
- Burn **134,890,680 SKY** from the [Pause Proxy](https://etherscan.io/address/0xBE8E3e3618f7474F8cB1d074A26afFef007E98FB) balance. This includes SKY acquired through both the regular Smart Burn Engine buybacks allocated to burning and the additional buybacks conducted in November 2026.
- Update the LSSKY->SKY farm vest by calling [`TreasuryFundedFarmingInit.updateFarmVest()`](https://github.com/sky-ecosystem/endgame-toolkit/blob/master/script/dependencies/treasury-funded-farms/TreasuryFundedFarmingInit.sol#L128) with the following parameters:
  - `dist`: [`0x675671A8756dDb69F7254AFB030865388Ef699Ee`](https://etherscan.io/address/0x675671A8756dDb69F7254AFB030865388Ef699Ee)
  - `vestTot`: **146,313,119 SKY**
  - `vestBgn`: `block.timestamp`
  - `vestTau`: **90 days**
- Decrease `splitter.hop` by 175 seconds, from 2,119 seconds to **1,944 seconds**.
- Decrease `rewardsDuration` in [`REWARDS_LSSKY_USDS`](https://etherscan.io/address/0x38E4254bD82ED5Ee97CD1C4278FAae748d998865) by 175 seconds, from 2,119 seconds to **1,944 seconds**.

### Return Non-Allocating Agent Genesis Capital to the Surplus Buffer

- **Authorization**: [Governance Poll ID 1664](https://vote.sky.money/polling/QmXWrfz5)
- **Proposal**: [Atlas Edit Weekly Cycle Proposal - Week Of 2026-12-14](https://forum.skyeco.com/t/atlas-edit-weekly-cycle-proposal-week-of-2026-12-14/28602)

If this executive proposal passes, then [`SUBPROXY_METHODS`](https://etherscan.io/address/0x5162489F4FEa651b76c75193387d08aAAC9CB52C) will be used to transfer the complete USDS balances held by the following SubProxies to [`MCD_BLOW2`](https://etherscan.io/address/0x81EFc7Dd25241acd8E5620F177E42F4857A02B79):

- [`CCEA1_SUBPROXY`](https://etherscan.io/address/0x64a2b7CfA832fE83BE6a7C1a67521B350519B9c1)
- [`AMATSU_SUBPROXY`](https://etherscan.io/address/0xF33B14329e7115dD0B40DBb2985E1A0Df10E3fAa)
- [`OZONE_SUBPROXY`](https://etherscan.io/address/0x9FE628BFc33f0352Bb1f93168881a9Ef93C8d2CF)
- [`KEEL_SUBPROXY`](https://etherscan.io/address/0x355CD90Ecb1b409Fdf8b64c4473C3B858dA2c310)

The `blow` function on `MCD_BLOW2` will then be called to add the transferred funds to the Surplus Buffer.

Approximately **50.3 million USDS**, including Genesis Capital, is expected to be returned to the Surplus Buffer through these transfers. The exact amount transferred from each SubProxy will depend on its USDS balance at the time of execution.

### Update stUSDS BEAM Rate Setter Parameters

- **Authorization**: [Governance Poll ID 1665](https://vote.sky.money/polling/QmcDY2uP)
- **Proposal**: [stUSDS BEAM Rate Setter Configuration](https://forum.skyeco.com/t/stusds-beam-rate-setter-configuration/27161/101)

If this executive proposal passes, then the following parameters of [`STUSDS_RATE_SETTER`](https://etherscan.io/address/0x30784615252B13E1DbE2bDf598627eaC297Bf4C5) will be updated:

- Decrease [`tau`](https://sky-atlas.io/#4f82fc17-4bcc-4623-b09b-b495c43b06f7) by 43,200 seconds, from 57,600 seconds (16 hours) to **14,400 seconds (4 hours)**.
- Increase [`stepStrBps` (`StUsdsRateSetter.strCfg.step`)](https://sky-atlas.io/#9d4cd92b-7e77-475b-a8f5-245ea29fe344) by 2,000 basis points, from 500 basis points to **2,500 basis points**.
- Increase [`stepDutyBps` (`StUsdsRateSetter.dutyCfg.step`)](https://sky-atlas.io/#9d4cd92b-7e77-475b-a8f5-245ea29fe344) by 2,000 basis points, from 500 basis points to **2,500 basis points**.

The remaining stUSDS BEAM parameters (`minStrBps`, `minDutyBps`, `maxStrBps`, `maxDutyBps`, `maxCap`, and `maxLine`) will remain unchanged.

### Safe Harbor Update

- **Authorization**: [Atlas A.2.11.1.2.3 - Safe Harbor Modifications](https://sky-atlas.io/#fcd868db-4a91-4ee0-baf5-1ebd40fc651e)

If this executive proposal passes, then the Safe Harbor Agreement will be updated to include the following account on **Ethereum Mainnet** (`eip155:1`):

- DssExecLib v0.1.0: [`0x99933a7b2982Ea2ad3d7e9027Cd034197aA562C2`](https://etherscan.io/address/0x99933a7b2982Ea2ad3d7e9027Cd034197aA562C2)

### Prime Agent Proxy Spells

If this executive proposal passes, then the Spark proxy spell with address [`0x105D08cd93F31eCeC6F60B22D37EF9b56125307f`](https://etherscan.io/address/0x105D08cd93F31eCeC6F60B22D37EF9b56125307f) and codehash `0xb3645c8042b4c4e6545ea26b43e23f3c05e288cc25f33b71d18268d076c8c4cd` will be whitelisted in the [Spark StarGuard](https://etherscan.io/address/0x6605aa120fe8b656482903E7757BaBF56947E45E).

If this executive proposal passes, then the Grove proxy spell with address [`0x8Ed8e56E73B456728FAD04D8DeC67cB83A1C0102`](https://etherscan.io/address/0x8Ed8e56E73B456728FAD04D8DeC67cB83A1C0102) and codehash `0xdeebd27cb11c74101b8ec441ba1f6aeaa7205171f582a6e489f2195953e7cd91` will be whitelisted in the [Grove StarGuard](https://etherscan.io/address/0xfc51CAa049E8894bEcFfB68c61095C3F3Ec8a880).

The proxy spells will not be executed directly by the Core Spell. Once whitelisted in their respective StarGuard modules, the proxy spells may be executed separately to implement the actions detailed below.

#### Spark Proxy Spell

The Pull Request for the Spark proxy spell can be viewed [here](https://github.com/sparkdotfi/spark-spells/pull/218).

The actions on Arbitrum, Base, and X Layer will be implemented through cross-chain payloads relayed by the Ethereum Spark proxy spell and subsequently executed on their respective networks.

The spUSDC migration and spUSDT rate limit updates detailed below require the December 3, 2026 Spark proxy spell to have been executed, as specified in the [Spark technical scope](https://forum.skyeco.com/t/december-17-2026-proposed-changes-to-spark-for-upcoming-spell/28579).

##### [Ethereum] Spark Savings - Move spUSDC from the Spark Liquidity Layer to the Existing Diamond PAU, Backed by sUSDC

- **Authorization**: [Spark Snapshot Poll](https://snapshot.org/#/s:sparkfi.eth/proposal/0x7e407135aaa052e3dfcc7118c2143e8b3213d7a3573f771fe25ff0a2f440ef2d)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-17-2026-proposed-changes-to-spark-for-upcoming-spell/28579)

If this executive proposal passes, then the Spark proxy spell will migrate Ethereum spUSDC operations from the Spark Liquidity Layer (SLL) to the existing spUSDC Diamond Parallelized Allocation Unit (DPAU), backed by sUSDC.

This migration will segregate the assets backing spUSDC deposits from Sky-allocated capital in the Spark Liquidity Layer.

The following actions will be taken:

- Enable the Spark Vault and Transfer Asset integrations on the spUSDC DPAU Controller.
- Grant `TAKER_ROLE` on spUSDC to the spUSDC DPAU ALM Proxy and revoke the role from the SLL ALM Proxy.
- Grant `SETTER_ROLE` on spUSDC to the Spark Vaults Administered Agent and revoke the role from the SLL ALM Proxy Freezable.
- Grant `ALLOCATOR_ROLE` on the spUSDC DPAU to the Spark Vaults Administered Agent and revoke the role from the existing spUSDC Administered Agent.
- Withdraw USDS from the sUSDS position held by the SLL ALM Proxy, convert it to USDC, and deposit the USDC into sUSDC on behalf of the spUSDC DPAU ALM Proxy. The amount will be determined by `spUSDC.assetsOutstanding()` at execution.

The following [rate limits](https://sky-atlas.io/#8efb0a11-b798-48eb-af19-f65b38f039b5) will be configured on the spUSDC DPAU:

- spUSDC take rate limit (`sparkVault_getTakeRateLimitKey`):
  - `maxAmount`: **Unlimited**
- USDC transfer rate limit to spUSDC (`transferAsset_getTransferRateLimitKey`):
  - `maxAmount`: **Unlimited**

The following rate limits on the existing Spark Liquidity Layer will be disabled:

- spUSDC take rate limit (`LIMIT_SPARK_VAULT_TAKE`):
  - `maxAmount`: **0 USDC**
  - `slope`: **0 USDC per day**
- USDC transfer rate limit to spUSDC (`LIMIT_ASSET_TRANSFER`):
  - `maxAmount`: **0 USDC**
  - `slope`: **0 USDC per day**

##### [Ethereum, Arbitrum] Spark Savings - Raise spUSDT Rate Limits Set at Deployment

- **Authorization**: [Spark Snapshot Poll](https://snapshot.org/#/s:sparkfi.eth/proposal/0x285a8884fc97fa298a737d9accad994251e755022cbf314a0668290a625ea99e)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-17-2026-proposed-changes-to-spark-for-upcoming-spell/28579)

If this executive proposal passes, then the Spark proxy spell will increase the following spUSDT-related [rate limits](https://sky-atlas.io/#8efb0a11-b798-48eb-af19-f65b38f039b5) to increase the capacity available to process Spark Savings withdrawals without requiring additional idle USDT balances.

###### Ethereum

- Spark Liquidity Layer DPAU:
  - USDS-to-USDT swap initiation rate limit (`getInitiateSwapRateLimitKey`):
    - `maxAmount`: **25 million USDS**
    - `slope`: **500 million USDS per day**
  - USDT-to-USDS swap initiation rate limit (`getInitiateSwapRateLimitKey`):
    - `maxAmount`: **25 million USDT**
    - `slope`: **500 million USDT per day**
- spUSDT DPAU:
  - USDT-denominated swap completion rate limit (`getCompleteSwapRateLimitKey`):
    - `maxAmount`: **25 million USDT**
    - `slope`: **500 million USDT per day**
  - USDS-denominated swap completion rate limit (`getCompleteSwapRateLimitKey`):
    - `maxAmount`: **25 million USDS**
    - `slope`: **500 million USDS per day**
  - spUSDT take rate limit (`sparkVault_getTakeRateLimitKey`):
    - `maxAmount`: **Unlimited**
  - USDT transfer rate limit to spUSDT (`transferAsset_getTransferRateLimitKey`):
    - `maxAmount`: **25 million USDT**
    - `slope`: **500 million USDT per day**
  - LayerZero USDT transfer rate limit to Arbitrum (endpoint `30110`):
    - `maxAmount`: **5 million USDT**
    - `slope`: **50 million USDT per day**
  - LayerZero USDT transfer rate limit to X Layer (endpoint `30274`):
    - `maxAmount`: **25 million USDT**
    - `slope`: **200 million USDT per day**

###### Arbitrum

- spUSDT DPAU:
  - spUSDT take rate limit (`sparkVault_getTakeRateLimitKey`):
    - `maxAmount`: **Unlimited**
  - USDT0 transfer rate limit to spUSDT (`transferAsset_getTransferRateLimitKey`):
    - `maxAmount`: **25 million USDT0**
    - `slope`: **300 million USDT0 per day**
  - LayerZero USDT0 transfer rate limit to Ethereum (endpoint `30101`):
    - `maxAmount`: **5 million USDT0**
    - `slope`: **50 million USDT0 per day**

##### [X Layer] Spark Savings - Enable Deposits into the Spark Blue Chip USDT0 Morpho Vault

- **Authorization**: [Spark Snapshot Poll](https://snapshot.org/#/s:sparkfi.eth/proposal/0xc848da9724b9d9b50d45c19b4318a7ae3d93df11d98582a01816c1e941d4d110)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-17-2026-proposed-changes-to-spark-for-upcoming-spell/28579)

If this executive proposal passes, then the Spark proxy spell will enable the X Layer spUSDT ALM Proxy to deposit into the [Spark Blue Chip USDT0 Morpho Vault](https://web3.okx.com/explorer/x-layer/evm/address/0x30382798803c8911828c6c08d62b03267ED5Cfce) with the following [rate limits](https://sky-atlas.io/#8efb0a11-b798-48eb-af19-f65b38f039b5) and maximum exchange rate:

- Deposit rate limit (`LIMIT_4626_DEPOSIT`):
  - `maxAmount`: **10 million USDT0**
  - `slope`: **100 million USDT0 per day**
- Withdrawal rate limit (`LIMIT_4626_WITHDRAW`):
  - `maxAmount`: **Unlimited**
- Maximum exchange rate:
  - `maxExchangeRate`: **3 USDT0 per whole vault share**

##### [Ethereum, Base, Arbitrum, X Layer] Spark Liquidity Layer - Remove Risk-Reducing Exit Rate Limits and Raise Withdrawal Funding Routes

- **Authorization**: [Spark Snapshot Poll](https://snapshot.org/#/s:sparkfi.eth/proposal/0x6cad20c4cc1a8fe87ed4515129b95052f6e182769ce7a7d1319d03ff24944d96)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-17-2026-proposed-changes-to-spark-for-upcoming-spell/28579)

If this executive proposal passes, then the Spark proxy spell will modify the following [rate limits](https://sky-atlas.io/#8efb0a11-b798-48eb-af19-f65b38f039b5) on the Spark Liquidity Layer and Diamond PAUs to facilitate risk-reducing withdrawals and increase the capacity of routes used to fund Spark Savings withdrawals.

###### Ethereum

- Spark Liquidity Layer:
  - Uniswap v4 PYUSD/USDS pool withdrawal rate limit (`LIMIT_UNISWAP_V4_WITHDRAW`):
    - `maxAmount`: **Unlimited**
  - Uniswap v4 USDT/USDS pool withdrawal rate limit (`LIMIT_UNISWAP_V4_WITHDRAW`):
    - `maxAmount`: **Unlimited**
  - CCTP V2 USDC transfer rate limit to Arbitrum (`LIMIT_USDC_TO_DOMAIN`, Circle domain `3`):
    - `maxAmount`: **50 million USDC**
    - `slope`: **50 million USDC per day**
- spUSDC DPAU:
  - CCTP V2 USDC transfer rate limit to X Layer (`cctp_getToDomainRateLimitKey`, Circle domain `37`):
    - `maxAmount`: **50 million USDC**
    - `slope`: **500 million USDC per day**

###### Base

- Spark Liquidity Layer:
  - PSM3 USDC withdrawal rate limit (`LIMIT_PSM_WITHDRAW`):
    - `maxAmount`: **Unlimited**

###### Arbitrum

- Spark Liquidity Layer:
  - PSM3 USDC withdrawal rate limit (`LIMIT_PSM_WITHDRAW`):
    - `maxAmount`: **Unlimited**
- Arbitrum DPAU:
  - CCTP V2 USDC transfer rate limit to Ethereum (`cctp_getToDomainRateLimitKey`, Circle domain `0`):
    - `maxAmount`: **50 million USDC**
    - `slope`: **500 million USDC per day**

###### X Layer

- spUSDC DPAU:
  - CCTP V2 USDC transfer rate limit to Ethereum (`cctp_getToDomainRateLimitKey`, Circle domain `0`):
    - `maxAmount`: **50 million USDC**
    - `slope`: **500 million USDC per day**

The corresponding deposit rate limits will remain unchanged.

##### [Base] Spark Liquidity Layer - Raise the CCTP V2 Rate Limit for USDC Sent to Ethereum

- **Authorization**: [Spark Snapshot Poll](https://snapshot.org/#/s:sparkfi.eth/proposal/0x085d490f49773f84aea89b20e8842670989b6e8a47abc7a4ec1054c860b46b78)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-17-2026-proposed-changes-to-spark-for-upcoming-spell/28579)

If this executive proposal passes, then the Spark proxy spell will increase the following [rate limit](https://sky-atlas.io/#8efb0a11-b798-48eb-af19-f65b38f039b5) on the Base DPAU:

- CCTP V2 USDC transfer rate limit to Ethereum (`cctp_getToDomainRateLimitKey`, Circle domain `0`):
  - `maxAmount`: **50 million USDC**
  - `slope`: **500 million USDC per day**

Following the suspension of CCTP V1 on December 1, 2026, the CCTP V2 route is used to return USDC from Base to Ethereum.

##### [Ethereum] Spark Liquidity Layer - Onboard Sentora x Spark PYUSD Morpho Vault

- **Authorization**: [Spark Snapshot Poll](https://snapshot.org/#/s:sparkfi.eth/proposal/0xd06c7059144dce1581c88d825c25c31f27f3f797885014eee10fa85e7330b36e)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-17-2026-proposed-changes-to-spark-for-upcoming-spell/28579)

If this executive proposal passes, then the Spark proxy spell will onboard the [Sentora x Spark PYUSD Morpho Vault](https://etherscan.io/address/0x5c0896de1d85AeEb77731f16f2cAfB3133947316) to the Spark Liquidity Layer with the following [rate limits](https://sky-atlas.io/#8efb0a11-b798-48eb-af19-f65b38f039b5) and maximum exchange rate:

- Deposit rate limit (`LIMIT_4626_DEPOSIT`):
  - `maxAmount`: **10 million PYUSD**
  - `slope`: **100 million PYUSD per day**
- Withdrawal rate limit (`LIMIT_4626_WITHDRAW`):
  - `maxAmount`: **Unlimited**
- Maximum exchange rate:
  - `maxExchangeRate`: **3 PYUSD per whole vault share**

##### [Ethereum] SparkLend - Configure Stablecoin Borrow Cap Automators and Update Non-Stablecoin Configurations

- **Authorization**: [Sky Atlas](https://sky-atlas.io/#6029a425-ad81-46c5-866d-94e2ff663873)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-17-2026-proposed-changes-to-spark-for-upcoming-spell/28579)

If this executive proposal passes, then the Spark proxy spell will add the following stablecoin Borrow Cap Automator configurations and update the existing non-stablecoin Supply and Borrow Cap Automator configurations on SparkLend.

###### Stablecoin Borrow Cap Automator Configurations

- USDC:
  - `max`: **Maximum supported borrow cap (`MAX_VALID_BORROW_CAP`)**
  - `gap`: **5 million USDC**
  - `increaseCooldown`: **15 minutes**
- DAI:
  - `max`: **Maximum supported borrow cap (`MAX_VALID_BORROW_CAP`)**
  - `gap`: **5 million DAI**
  - `increaseCooldown`: **15 minutes**
- RLUSD:
  - `max`: **Maximum supported borrow cap (`MAX_VALID_BORROW_CAP`)**
  - `gap`: **5 million RLUSD**
  - `increaseCooldown`: **15 minutes**
- PYUSD:
  - `max`: **Maximum supported borrow cap (`MAX_VALID_BORROW_CAP`)**
  - `gap`: **5 million PYUSD**
  - `increaseCooldown`: **15 minutes**
- USDT:
  - `max`: **Maximum supported borrow cap (`MAX_VALID_BORROW_CAP`)**
  - `gap`: **25 million USDT**
  - `increaseCooldown`: **15 minutes**
- USDS:
  - `max`: **Maximum supported borrow cap (`MAX_VALID_BORROW_CAP`)**
  - `gap`: **25 million USDS**
  - `increaseCooldown`: **15 minutes**

###### Non-Stablecoin Cap Automator Configurations

- WETH:
  - Supply Cap Automator:
    - `max`: **Maximum supported supply cap (`MAX_VALID_SUPPLY_CAP`)**
    - `gap`: **25,000 WETH**
    - `increaseCooldown`: **1 hour**
  - Borrow Cap Automator:
    - `max`: **Maximum supported borrow cap (`MAX_VALID_BORROW_CAP`)**
    - `gap`: **10,000 WETH**
    - `increaseCooldown`: **1 hour**
- wstETH:
  - Supply Cap Automator:
    - `max`: **Maximum supported supply cap (`MAX_VALID_SUPPLY_CAP`)**
    - `gap`: **20,000 wstETH**
    - `increaseCooldown`: **1 hour**
- weETH:
  - Supply Cap Automator:
    - `max`: **Maximum supported supply cap (`MAX_VALID_SUPPLY_CAP`)**
    - `gap`: **2,500 weETH**
    - `increaseCooldown`: **1 hour**
- cbBTC:
  - Supply Cap Automator:
    - `max`: **Maximum supported supply cap (`MAX_VALID_SUPPLY_CAP`)**
    - `gap`: **250 cbBTC**
    - `increaseCooldown`: **1 hour**
  - Borrow Cap Automator:
    - `max`: **Maximum supported borrow cap (`MAX_VALID_BORROW_CAP`)**
    - `gap`: **50 cbBTC**
    - `increaseCooldown`: **1 hour**
- WBTC:
  - Supply Cap Automator:
    - `max`: **Maximum supported supply cap (`MAX_VALID_SUPPLY_CAP`)**
    - `gap`: **250 WBTC**
    - `increaseCooldown`: **1 hour**

The maximum supported supply and borrow caps refer to the largest values supported by the respective SparkLend cap parameters. These changes will update the Cap Automator configurations without directly modifying the underlying market supply and borrow caps. The market caps will be adjusted through subsequent executions of the Cap Automator.

The DAI and USDS reserves, which do not currently have borrow caps, will have their initial borrow caps established upon subsequent execution of the Cap Automator, based on outstanding borrows and the configured gaps.

The existing maximum supply cap configuration of 500,000 weETH will be replaced with `MAX_VALID_SUPPLY_CAP`. Compliance with Spark's applicable weETH allocation limits in the Atlas will be maintained through the Spark ALM Planner and relayer controls rather than through the configured maximum of the Supply Cap Automator.

All other Cap Automator configurations will remain unchanged.

##### [Ethereum] SparkLend - Claim Accrued SparkLend Reserves and Route Them to the SLL and Spark Operations Multisig

- **Authorization**: [Sky Atlas](https://sky-atlas.io/#ea73f176-0b94-4e93-b1ee-ca498ac5a6c6)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-17-2026-proposed-changes-to-spark-for-upcoming-spell/28579)

If this executive proposal passes, then the Spark proxy spell will claim all accrued SparkLend reserves and transfer the resulting spToken balances as follows:

- DAI, USDS, USDC, PYUSD, USDT, USDG, and RLUSD spTokens will be transferred to the [Spark Liquidity Layer ALM Proxy](https://etherscan.io/address/0x1601843c5E9bC251A3272907010AFa41Fa18347E).
- All other reserve spTokens will be transferred to the [Spark Operations Multisig](https://etherscan.io/address/0x2E1b01adABB8D4981863394bEa23a1263CBaeDfC).

##### [Ethereum] Spark Treasury - Transfer January 2027 Grants to the Spark Foundation and Spark Assets Foundation

- **Authorization**: [Governance Poll ID 1663](https://vote.sky.money/polling/QmdVBgE4)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-17-2026-proposed-changes-to-spark-for-upcoming-spell/28579)

If this executive proposal passes, then the Spark proxy spell will transfer the following grants for January 2027 from the [Spark SubProxy](https://etherscan.io/address/0x3300f198988e4C9C63F75dF86De36421f06af8c4):

- **865,000 USDS** to the [Spark Foundation Multisig](https://etherscan.io/address/0x92e4629a4510AF5819d7D1601464C233599fF5ec).
- **45,000 USDS** to the [Spark Assets Foundation Multisig](https://etherscan.io/address/0xEabCb8C0346Ac072437362f1692706BA5768A911).

##### [Ethereum] Spark Treasury - Burn SPK Bought Back with Spark Revenue

- **Authorization**: [Spark Snapshot Poll](https://snapshot.org/#/s:sparkfi.eth/proposal/0xf3ab62d405c6dd910e89f6b30d8c863ca2a3974d0c6b44326a4e1992a47a34f7)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-17-2026-proposed-changes-to-spark-for-upcoming-spell/28579)

If this executive proposal passes, then the Spark proxy spell will burn **203,814,464.427426847666843817 SPK** held by the [Spark SubProxy](https://etherscan.io/address/0x3300f198988e4C9C63F75dF86De36421f06af8c4). These tokens were acquired through SPK buybacks funded by Spark revenue.

#### Grove Proxy Spell

The Pull Request for the Grove proxy spell can be viewed [here](https://github.com/grove-labs/grove-spells/pull/91).

##### [Ethereum] Grove Treasury - Transfer 800,000 USDS to the Grove Foundation Multisig for December 2026

- **Authorization**: [Governance Poll ID 1663](https://vote.sky.money/polling/QmdVBgE4)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-17-2026-proposed-changes-to-grove-for-upcoming-spell/28566)

If this executive proposal passes, then the Grove proxy spell will transfer **800,000 USDS** from the [Grove SubProxy](https://etherscan.io/address/0x1369f7b2b38c76B6478c0f0E66D94923421891Ba) to the [Grove Foundation Multisig](https://etherscan.io/address/0xE3EC4CC359E68c9dCE15Bf667b1aD37Df54a5a42) for December 2026 operating expenses.

##### [Ethereum] Grove Liquidity Layer - Lower USDC and AUSD Swap Rate Limits on the Uniswap v3 AUSD/USDC Swaps Instance

- **Authorization**: [Grove Snapshot Poll](https://snapshot.box/#/s:grovefinance.eth/proposal/0xfb9492d24b4af075640e4ae8a19208f57287bfd4b908e0c86bc9d2bc5c132f81)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-17-2026-proposed-changes-to-grove-for-upcoming-spell/28566)

If this executive proposal passes, then the Grove proxy spell will update the following [rate limits](https://sky-atlas.io/#8efb0a11-b798-48eb-af19-f65b38f039b5) on the [Grove ALM Rate Limits (Mainnet)](https://etherscan.io/address/0x5F5cfCB8a463868E37Ab27B5eFF3ba02112dF19a) for swaps through the [Uniswap v3 AUSD/USDC pool](https://etherscan.io/address/0xbAFeAd7c60Ea473758ED6c6021505E8BBd7e8E5d):

- USDC swap rate limit (`LIMIT_UNISWAP_V3_SWAP`):
  - `maxAmount`: **5 million USDC** (unchanged)
  - `slope`: **10 million USDC per day**
- AUSD swap rate limit (`LIMIT_UNISWAP_V3_SWAP`):
  - `maxAmount`: **5 million AUSD** (unchanged)
  - `slope`: **10 million AUSD per day**

These changes will decrease the `slope` of both rate limits by 90%, from 100 million to 10 million units of the respective asset per day, to reduce Grove's exposure to Uniswap v3 swaps.

The rate limits associated with the Uniswap v3 AUSD/USDC LP Instance and the Grove Diamond PAU Uniswap v3 AUSD/USDC Instance will remain unchanged by this proxy spell.

---

## Review

Community debate on these topics can be found on the Sky [Governance forum](https://forum.skyeco.com/). Please review any linked threads to inform your position before voting.

---

## Resources

Additional information about the Governance process can be found in the [Operational Manual](https://manual.makerdao.com).

To add current and upcoming votes to your calendar, please see the [Sky Governance Calendar](https://manual.makerdao.com/makerdao/calendars/governance-calendar).

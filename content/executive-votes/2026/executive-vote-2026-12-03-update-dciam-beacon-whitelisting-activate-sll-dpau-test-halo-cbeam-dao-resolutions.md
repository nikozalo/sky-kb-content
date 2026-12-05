---
title: Template - [Executive Vote] DC-IAM Parameter Updates, Delayed Upgrade Penalty Increase, WBTC Liquidation Incentive Decrease, Grove Funding Transfer, Facet Whitelisting, Spark Liquidity Layer DPAU Facet Whitelist and cBEAM Activation, cBEAM Activation for Test Halo DPAU, DAO Resolutions, Update Safe Harbor Agreement, Test Halo and Prime Agent Proxy Spells - December 3, 2026
summary: Increase DC-IAM parameters for Osero, increase the MKR-SKY Delayed Upgrade Penalty, decrease WBTC liquidation kick incentives, execute a funding transfer for Grove, whitelist NFATPrimeFacet and NFATHaloFacet on the Sky Beacon, register SwapAssetFacet and activate the cBEAM for the Spark SLL DPAU, activate the cBEAM for the Test Halo DPAU, approve two DAO Resolutions, update the Safe Harbor Agreement, whitelist proxy spells for Test Halo, Spark, and Osero.
date: 2026-12-03T00:00:00.000Z
address: "0x0EC60CeA8aEf962C25a57ee5E3eF38100212Bf68"
---

# [Executive Proposal] DC-IAM Parameter Updates, Delayed Upgrade Penalty Increase, WBTC Liquidation Incentive Decrease, Grove Funding Transfer, Facet Whitelisting, Spark Liquidity Layer DPAU Facet Whitelist and cBEAM Activation, cBEAM Activation for Test Halo DPAU, DAO Resolutions, Update Safe Harbor Agreement, Test Halo and Prime Agent Proxy Spells - December 3, 2026

The Core Facilitator, Sidestream, and Dewiz have placed an executive proposal into the voting system. SKY holders should vote for this proposal if they support the following alterations to the Sky Protocol.

If you are new to voting in the Sky Protocol, please see the [voting guide](https://manual.makerdao.com/governance/voting-in-makerdao/on-chain-governance) to learn how voting works.

---

## Executive Summary

If this executive proposal passes, the following **actions** will occur within the Sky Protocol:

- Debt Ceiling Instant Access Module (DC-IAM) parameters for Osero will be updated.
- The MKR-SKY Delayed Upgrade Penalty will be increased.
- WBTC liquidation `kick` incentives will be decreased.
- A Grove funding transfer will be executed.
- NFATPrimeFacet and NFATHaloFacet will be whitelisted on the Sky Beacon.
- SwapAssetFacet will be registered and the cBEAM will be activated for Spark's SLL DPAU.
- The cBEAM for Test Halo's DPAU will be activated.
- A DAO Resolution to appoint Fortification Foundation as supervisor of RWAF will be approved.
- A DAO Resolution to appoint Fortification Foundation as supervisor of TACO will be approved.
- The Safe Harbor Agreement will be updated.
- A Test Halo proxy spell and proxy spells for Spark and Osero will be whitelisted in their respective StarGuard modules.

**Voting for this executive proposal will place your SKY in support of the actions outlined above.**

Unless otherwise noted, the actions listed above are subject to the [GSM Pause Delay](https://sky-atlas.io/#3c9545d9-775f-4149-88bf-7d297b5302c6). This means that if this executive proposal passes, the changes and additions listed above will only become active in the Sky Protocol after the GSM Pause Delay has expired. The GSM Pause Delay is currently set to [**48 hours**](https://sky-atlas.io/#db442d8a-8d98-47a2-b162-01c2adc22b67).

This executive proposal includes an office-hours modifier that means that it **can only be executed between 14:00 and 21:00 UTC, Monday - Friday**.

If this executive proposal does not pass within 30 days, then it will expire and can no longer have any effect on the Sky Protocol.

---

## Proposal Details

### Increase DC-IAM Parameters for Osero

- **Authorization**: [Sky Atlas](https://sky-atlas.io/#41a1ae38-4f5c-468f-b6ba-47e16ecc5aec)
- **Proposal**: [Prime Request](https://forum.skyeco.com/t/december-3-2026-proposed-changes-to-osero-for-upcoming-spell/28433)

If this executive proposal passes, then the following DC-IAM parameters will apply to `ALLOCATOR-PRYSM-A`:

- Increase the [Maximum Debt Ceiling (`line`)](https://sky-atlas.io/#6ba18f25-dae8-4fa5-929e-3c7071b70107) by 400 million USDS, from 100 million USDS to **500 million USDS**.
- Increase the [Target Available Debt (`gap`)](https://sky-atlas.io/#07353080-4346-4ffd-bfc8-913cac78776a) by 135 million USDS, from 15 million USDS to **150 million USDS**.
- Leave the [Ceiling Increase Cooldown (`ttl`)](https://sky-atlas.io/#a5ae79ad-9460-41a3-8dbf-65605f54b79b) unchanged at **86,400 seconds (24 hours)**.

### Increase the MKR-SKY Delayed Upgrade Penalty

- **Authorization**: [Sky Atlas](https://sky-atlas.io/#ec820ddb-5d12-43d8-81b7-a7602a70332a)
- **Proposal**: [Forum Proposal](https://forum.skyeco.com/t/delayed-migration-penalty-update-december-3rd-spell/28537)

If this executive proposal passes, then the [MKR to SKY Delayed Upgrade Penalty](https://sky-atlas.io/#ec820ddb-5d12-43d8-81b7-a7602a70332a) will be increased by 1 percentage point from 5% to **6%**.

### Set WBTC Liquidation Incentives to 0

- **Authorization**: [Governance Poll ID 1661](https://vote.sky.money/polling/QmZuSMk6)
- **Proposal**: [Forum Proposal](https://forum.skyeco.com/t/december-3-2026-wbtc-a-wbtc-b-wbtc-c-kick-incentive-changes/28503)

If this executive proposal passes, then liquidation `kick` incentives for the WBTC vaults will be reduced as follows:

#### WBTC-A

- Decrease the [Flat Kick Incentive (`tip`)](https://sky-atlas.io/#e883adc9-b624-438b-8a4b-981ffe741478) by 250 DAI, from 250 DAI to **0 DAI**.
- Decrease the [Proportional Kick Incentive (`chip`)](https://sky-atlas.io/#e92d5797-9d72-455b-95a3-7fca9bb68071) by 0.10 percentage points, from 0.10% to **0%**.

#### WBTC-B

- Decrease the [Flat Kick Incentive (`tip`)](https://sky-atlas.io/#e883adc9-b624-438b-8a4b-981ffe741478) by 250 DAI, from 250 DAI to **0 DAI**.
- Decrease the [Proportional Kick Incentive (`chip`)](https://sky-atlas.io/#e92d5797-9d72-455b-95a3-7fca9bb68071) by 0.10 percentage points, from 0.10% to **0%**.

#### WBTC-C

- Decrease the [Flat Kick Incentive (`tip`)](https://sky-atlas.io/#e883adc9-b624-438b-8a4b-981ffe741478) by 250 DAI, from 250 DAI to **0 DAI**.
- Decrease the [Proportional Kick Incentive (`chip`)](https://sky-atlas.io/#e92d5797-9d72-455b-95a3-7fca9bb68071) by 0.10 percentage points, from 0.10% to **0%**.

### Grove Funding Transfer

- **Authorization**: [Governance Poll ID 1662](https://vote.sky.money/polling/QmWCEXGG)
- **Proposal**: [Forum Proposal](https://forum.skyeco.com/t/bootstrapping-governance-poll-december-1-2026-temporary-use-of-genesis-capital-by-grove/28555)

If this executive proposal passes, then [`SUBPROXY_METHODS`](https://etherscan.io/address/0x5162489F4FEa651b76c75193387d08aAAC9CB52C) will be used to execute the following transfer:

- Transfer **5 million USDS** from [`GROVE_SUBPROXY`](https://etherscan.io/address/0x1369f7b2b38c76B6478c0f0E66D94923421891Ba) to Grove Foundation at [0xE3EC4CC359E68c9dCE15Bf667b1aD37Df54a5a42](https://etherscan.io/address/0xE3EC4CC359E68c9dCE15Bf667b1aD37Df54a5a42).
- 

This transfer will facilitate the [Strategic Investment outlined in the Grove Artifact](https://forum.skyeco.com/t/grove-artifact-edit-proposal-strategic-investment-in-sky-tokens/28552), including the temporary use of Grove's Genesis Capital, as specified in the linked [Bootstrapping Atlas Edit Proposal](https://forum.skyeco.com/t/bootstrapping-governance-poll-december-1-2026-temporary-use-of-genesis-capital-by-grove/28555).

### Whitelist NFATPrimeFacet and NFATHaloFacet on Sky Beacon

- **Authorization**: [Governance Poll ID 1659](https://vote.sky.money/polling/QmcSj3Aa)
- **Proposal**: [Technical Scope](https://forum.skyeco.com/t/technical-scope-for-whitelisting-new-nfat-facets/28516)

If this executive proposal passes, then NFATPrimeFacet and NFATHaloFacet will be whitelisted on the [Sky Beacon](https://etherscan.io/address/0x829dC2b7E94B1954F0764E573f2E0d45Afa28199) through the following actions:

#### NFATPrimeFacet

Call [BeaconConfig.setNFATPrimeIntegration](https://github.com/sky-ecosystem/diamond-pau/blob/b0b7efd0d56f83b4543381750283fb77c718d3e5/src/libraries/BeaconConfig.sol#L1367-L1374) with the following arguments:

- `beacon`: PAU_BEACON ([0x829dC2b7E94B1954F0764E573f2E0d45Afa28199](https://etherscan.io/address/0x829dC2b7E94B1954F0764E573f2E0d45Afa28199))
- `facet`: NFAT_PRIME_FACET ([0x74d139d6e730F29D62F2Acc6A3b59dF2f2d6D9A8](https://etherscan.io/address/0x74d139d6e730F29D62F2Acc6A3b59dF2f2d6D9A8))

#### NFATHaloFacet

Call [BeaconConfig.setNFATHaloIntegration](https://github.com/sky-ecosystem/diamond-pau/blob/b0b7efd0d56f83b4543381750283fb77c718d3e5/src/libraries/BeaconConfig.sol#L1301-L1308) with the following arguments:

- `beacon`: PAU_BEACON ([0x829dC2b7E94B1954F0764E573f2E0d45Afa28199](https://etherscan.io/address/0x829dC2b7E94B1954F0764E573f2E0d45Afa28199))
- `facet`: NFAT_HALO_FACET ([0xFB0b4Ff6507d57a0ac7BD10b53C1F2De827F87C1](https://etherscan.io/address/0xFB0b4Ff6507d57a0ac7BD10b53C1F2De827F87C1))

### Register SwapAssetFacet and Activate cBEAM for Spark's SLL DPAU

- **Authorization**: [Governance Poll ID 1660](https://vote.sky.money/polling/Qmb95zHS)
- **Proposal**: [Technical Scope](https://forum.skyeco.com/t/technical-scope-to-register-swapassetfacet-and-spark-s-sll-dpau-cbeam-activation/28517)

If this executive proposal passes, then SwapAssetFacet will be whitelisted on the Sky Beacon, with initial [rate limits](https://sky-atlas.io/#8efb0a11-b798-48eb-af19-f65b38f039b5) for USDS-to-USDT and USDT-to-USDS swaps, and the cBEAM for Spark's Spark Liquidity Layer (SLL) DPAU will be activated through the following actions:

#### Whitelist SwapAssetFacet on the Ethereum DPAU Beacon

Call [BeaconConfig.setSwapAssetIntegration](https://github.com/sky-ecosystem/diamond-pau/blob/b0b7efd0d56f83b4543381750283fb77c718d3e5/src/libraries/BeaconConfig.sol#L1824-L1831) with the following arguments:

- `beacon`: PAU_BEACON ([0x829dC2b7E94B1954F0764E573f2E0d45Afa28199](https://etherscan.io/address/0x829dC2b7E94B1954F0764E573f2E0d45Afa28199))
- `facet`: SWAP_ASSET_FACET [0x68A6f3b1d189d00A226A8C710B45a4bb93A74B79](https://etherscan.io/address/0x68A6f3b1d189d00A226A8C710B45a4bb93A74B79)

#### Activate cBEAM for Spark's Ethereum SLL DPAU

- Call [PAS_STATE.addCBeam](https://github.com/sky-ecosystem/pas/blob/5263f26010d6543c7a95b3b2a94533e456af1911/src/BeamState.sol#L210-L213) with the following arguments:
  - `cBeam`: [0x492aae70E59551768BAF3c7159d3f951B6ed76Fe](https://etherscan.io/address/0x492aae70E59551768BAF3c7159d3f951B6ed76Fe)
- Call [PAS_STATE.addRateLimits](https://github.com/sky-ecosystem/pas/blob/5263f26010d6543c7a95b3b2a94533e456af1911/src/BeamState.sol#L186-L189) with the following arguments:
  - `rateLimits_`: [0x03ab480f320fdb14a2e17eD7aaE230acf7bA7661](https://etherscan.io/address/0x03ab480f320fdb14a2e17eD7aaE230acf7bA7661)
- Call [PAS_STATE.setCBeamForRateLimits](https://github.com/sky-ecosystem/pas/blob/5263f26010d6543c7a95b3b2a94533e456af1911/src/BeamState.sol#L225-L230) with the following arguments:
  - `rateLimits_`: [0x03ab480f320fdb14a2e17eD7aaE230acf7bA7661](https://etherscan.io/address/0x03ab480f320fdb14a2e17eD7aaE230acf7bA7661)
  - `cBeam`: [0x492aae70E59551768BAF3c7159d3f951B6ed76Fe](https://etherscan.io/address/0x492aae70E59551768BAF3c7159d3f951B6ed76Fe)
- Call [PAS_STATE.addController](https://github.com/sky-ecosystem/pas/blob/5263f26010d6543c7a95b3b2a94533e456af1911/src/BeamState.sol#L198-L201) with the following arguments:
  - `controller`: [0x27d6e586b81ec506B620D80Dfd59eB810dC1e988](https://etherscan.io/address/0x27d6e586b81ec506B620D80Dfd59eB810dC1e988)
- Call [PAS_STATE.setCBeamForController](https://github.com/sky-ecosystem/pas/blob/5263f26010d6543c7a95b3b2a94533e456af1911/src/BeamState.sol#L237-L242) with the following arguments:
  - `controller`: [0x27d6e586b81ec506B620D80Dfd59eB810dC1e988](https://etherscan.io/address/0x27d6e586b81ec506B620D80Dfd59eB810dC1e988)
  - `cBeam`: [0x492aae70E59551768BAF3c7159d3f951B6ed76Fe](https://etherscan.io/address/0x492aae70E59551768BAF3c7159d3f951B6ed76Fe)
- Call [PAS_STATE.addInitControllerActions](https://github.com/sky-ecosystem/pas/blob/5263f26010d6543c7a95b3b2a94533e456af1911/src/BeamState.sol#L259-L262) with the following arguments:
  - `data`: ABI-encoded removeIntegrations(bytes32[]) with `SWAP_ASSET_FACET` as the sole integration ID
  - `controller`: [0x27d6e586b81ec506B620D80Dfd59eB810dC1e988](https://etherscan.io/address/0x27d6e586b81ec506B620D80Dfd59eB810dC1e988)

#### Configure the Initial USDS-to-USDT Swap Rate Limit in PAS

Call [PAS_STATE.addInitRateLimits](https://github.com/sky-ecosystem/pas/blob/5263f26010d6543c7a95b3b2a94533e456af1911/src/BeamState.sol#L249-L252) with the following arguments:

- `key`: `0x5f00748b7c4ab712176d8c8fd5aa13827a010c43b3c624cfa4caf56fc588b39e`
- `rateLimits_`: [0x03ab480f320fdb14a2e17eD7aaE230acf7bA7661](https://etherscan.io/address/0x03ab480f320fdb14a2e17eD7aaE230acf7bA7661)
- `maxAmount`: **10 million USDS**
- `slope`: **200 million USDS per day**

#### Configure the Initial USDT-to-USDS Swap Rate Limit in PAS

Call [PAS_STATE.addInitRateLimits](https://github.com/sky-ecosystem/pas/blob/5263f26010d6543c7a95b3b2a94533e456af1911/src/BeamState.sol#L249-L252) with the following arguments:

- `key`: `0xc2c667eed28a94ce69475599aa8145917a447a9c6259b084a78e763dc090c294`
- `rateLimits_`: [0x03ab480f320fdb14a2e17eD7aaE230acf7bA7661](https://etherscan.io/address/0x03ab480f320fdb14a2e17eD7aaE230acf7bA7661)
- `maxAmount`: **10 million USDT**
- `slope`: **200 million USDT per day**

### Activate cBEAM for Test Halo's DPAU

- **Authorization**: [Governance Poll ID 1660](https://vote.sky.money/polling/Qmb95zHS)
- **Proposal**: [Technical Scope](https://forum.skyeco.com/t/technical-scope-for-test-halo-cbeam-activation/28544)

If this executive proposal passes, then the cBEAM for Test Halo's DPAU will be activated through the following actions:

- Call [PAS_STATE.addCBeam](https://github.com/sky-ecosystem/pas/blob/5263f26010d6543c7a95b3b2a94533e456af1911/src/BeamState.sol#L210-L213) with the following arguments:
  - `cBeam`: [0x5913E9E1E5833Fd942957b094eBbA55743ccf95E](https://etherscan.io/address/0x5913E9E1E5833Fd942957b094eBbA55743ccf95E)
- Call [PAS_STATE.addRateLimits](https://github.com/sky-ecosystem/pas/blob/5263f26010d6543c7a95b3b2a94533e456af1911/src/BeamState.sol#L186-L189) with the following arguments:
  - `rateLimits_`: [0x372d6D3f411039B2341203EAB3CCC89D799aC0AE](https://etherscan.io/address/0x372d6D3f411039B2341203EAB3CCC89D799aC0AE)
- Call [PAS_STATE.addController](https://github.com/sky-ecosystem/pas/blob/5263f26010d6543c7a95b3b2a94533e456af1911/src/BeamState.sol#L198-L201) with the following arguments:
  - `controller`: [0x37F628D95ceC5aDA038A1cca734573dbcb79d1cB](https://etherscan.io/address/0x37F628D95ceC5aDA038A1cca734573dbcb79d1cB)
- Call [PAS_STATE.setCBeamForRateLimits](https://github.com/sky-ecosystem/pas/blob/5263f26010d6543c7a95b3b2a94533e456af1911/src/BeamState.sol#L225-L230) with the following arguments:
  - `rateLimits_`: [0x372d6D3f411039B2341203EAB3CCC89D799aC0AE](https://etherscan.io/address/0x372d6D3f411039B2341203EAB3CCC89D799aC0AE)
  - `cBeam`: [0x5913E9E1E5833Fd942957b094eBbA55743ccf95E](https://etherscan.io/address/0x5913E9E1E5833Fd942957b094eBbA55743ccf95E)
- Call [PAS_STATE.setCBeamForController](https://github.com/sky-ecosystem/pas/blob/5263f26010d6543c7a95b3b2a94533e456af1911/src/BeamState.sol#L237-L242) with the following arguments:
  - `controller`: [0x37F628D95ceC5aDA038A1cca734573dbcb79d1cB](https://etherscan.io/address/0x37F628D95ceC5aDA038A1cca734573dbcb79d1cB)
  - `cBeam`: [0x5913E9E1E5833Fd942957b094eBbA55743ccf95E](https://etherscan.io/address/0x5913E9E1E5833Fd942957b094eBbA55743ccf95E)

### DAO Resolution to Appoint Fortification Foundation as Supervisor of RWA Foundation

- **Authorization**: [Core Facilitator Approval](https://forum.skyeco.com/t/dao-resolution-rwa-foundation-service-provider-changes/22866/4)
- **Proposal**: [Forum Proposal](https://forum.skyeco.com/t/dao-resolution-rwa-foundation-service-provider-changes/22866/3)

If this executive proposal passes, then the DAO Resolution with hash [`bafkreidxmwchm5ri7obcsjnvtppr5ghhbi6e5p7nxmxjfdn6kkk7xjivgy`](https://gateway.pinata.cloud/ipfs/bafkreidxmwchm5ri7obcsjnvtppr5ghhbi6e5p7nxmxjfdn6kkk7xjivgy) will be approved. This will appoint Fortification Foundation as a supervisor of RWA Foundation.

### DAO Resolution to Appoint Fortification Foundation as Supervisor of TACO Foundation

- **Authorization**: [Core Facilitator Approval](https://forum.skyeco.com/t/dao-resolution-taco-foundation-supervisor-changes/28429/2)
- **Proposal**: [Forum Proposal](https://forum.skyeco.com/t/dao-resolution-taco-foundation-supervisor-changes/28429)

If this executive proposal passes, then the DAO Resolution with hash [`bafkreianvb4nd5wohxnhfu23fhnrrekgoozcexvkkdac25pazc27o2ugpe`](https://gateway.pinata.cloud/ipfs/bafkreianvb4nd5wohxnhfu23fhnrrekgoozcexvkkdac25pazc27o2ugpe) will be approved. This will appoint Fortification Foundation as a supervisor of TACO Foundation.

### Safe Harbor Update

- **Authorization**: [Atlas A.2.11.1.2.3](https://sky-atlas.io/#fcd868db-4a91-4ee0-baf5-1ebd40fc651e)

If this executive proposal passes, the Safe Harbor Agreement will be updated to include the 18 contracts added or utilized by this spell and associated Prime spells.

#### Ethereum Mainnet

- [`NFAT_PRIME_FACET`](https://etherscan.io/address/0x74d139d6e730F29D62F2Acc6A3b59dF2f2d6D9A8)
- [`NFAT_HALO_FACET`](https://etherscan.io/address/0xFB0b4Ff6507d57a0ac7BD10b53C1F2De827F87C1)
- [`SWAP_ASSET_FACET`](https://etherscan.io/address/0x68A6f3b1d189d00A226A8C710B45a4bb93A74B79)
- [`TEST_NFAT_FACILITY`](https://etherscan.io/address/0x02Cb9629B0806b11202C59433eCe4e664C521128)
- [`PAU Factory`](https://etherscan.io/address/0x6DDe998F76DdbBb71AC0FB6232a31f857729081C)
- [`Administered Agent Factory`](https://etherscan.io/address/0x0A709F4cD17cB7786b4F715BdAD2d6360eA31Cea)
- [`PAU Factory`](https://etherscan.io/address/0x2ABf3A4d45Ad58c6e44897e117b4A173DfD76317)
- [`Administered Agent Factory`](https://etherscan.io/address/0x73EE3d0398BaF9ef5731Eb35ea7BFa7B741067b4)
- [`SPARK_PAU_FACTORY`](https://etherscan.io/address/0x099a9044c1e9e621A607Ab3a58dd302966788bB5)

#### Arbitrum

- [`L2_SPARK_BEACON`](https://arbiscan.io/address/0xd4E518B9874a3DFa5EcE965342b51e6CCc3c216F)
- [`L2_SPARK_PAU_FACTORY`](https://arbiscan.io/address/0x06EC2e7548CD07cEEEe5217c75F832bcbAd23ddE)
- [`L2_ADMINISTERED_AGENT_FACTORY`](https://arbiscan.io/address/0xB6425948aD24da14eDEA099c9941Ce79467a0893)
- [`L2_AAVE_FACET`](https://arbiscan.io/address/0x87283A01Ea95c419823e25dF9873d75B69a26cD6)
- [`L2_LAYER_ZERO_FACET`](https://arbiscan.io/address/0x07E815d85C633513046F414fA615cfc9c52369EF)
- [`L2_TRANSFER_ASSET_FACET`](https://arbiscan.io/address/0xE86548955Ced4d942C794AC506736769Efc18178)
- [`L2_SPARK_VAULT_FACET`](https://arbiscan.io/address/0xa293a5CAdC903B005af0cc531BFEEc05213d233C)
- [`L2_ERC4626_FACET`](https://arbiscan.io/address/0x56220DA4409CA775d574EF3E28Ab584E9c089e9a)
- [`L2_UNISWAP_V4_FACET`](https://arbiscan.io/address/0x0260Cd3aC811928696f36c1ff085823c21B4D671)

### Halo Proxy Spell

If this executive proposal passes, then the Test Halo proxy spell with address [`0x55Bfa6B09875F79Be68FFaDd3135ec4C8eB1C4f4`](https://etherscan.io/address/0x55Bfa6B09875F79Be68FFaDd3135ec4C8eB1C4f4) and codehash `0xa0e4500b3667f19ac759f7d9006c6ba21a4d87f6a5a120fb70cddff0f55bc5cb` will be whitelisted in the [Test Halo StarGuard](https://etherscan.io/address/0x5dc7A3700Dc0508f5E127FA23acd83cc2E1D6056).

#### Test Halo Proxy Spell

The Pull Request for the Test Halo proxy spell can be viewed [here](https://github.com/sky-ecosystem/test-halo-spells/pull/1).

##### Test Halo Launch and NFAT Facility Initialization

- **Authorization**: [Governance Poll ID 1660](https://vote.sky.money/polling/Qmb95zHS), [Governance Poll ID 1659](https://vote.sky.money/polling/QmcSj3Aa)
- **Proposal**: [Technical Scope](https://forum.skyeco.com/t/technical-scope-for-the-test-halo-launch-and-nfat-facility-initialization/28543)

If this executive proposal passes, then the Test Halo proxy spell will initialize the deployed Test NFAT Facility and its Diamond PAU on Ethereum mainnet, including the AdministeredAgent, so Test Halo can issue NFATs to Osero and repay principal and test interest through the following actions:

###### Initialize the Diamond PAU

Call [PAUInit.init](https://github.com/sky-ecosystem/diamond-pau/blob/b0b7efd0d56f83b4543381750283fb77c718d3e5/deploy/PAUInit.sol#L89) with:

- `inst.accessControls`: [0x241c83227a30D5C28Ab8641F99B2708ffb8B11e7](https://etherscan.io/address/0x241c83227a30D5C28Ab8641F99B2708ffb8B11e7) (Test Halo AccessControls)
- `inst.almProxy`: [0xBEE5C2E8436e9834e6890A528E5B294D93b2Eec7](https://etherscan.io/address/0xBEE5C2E8436e9834e6890A528E5B294D93b2Eec7) (Test Halo ALMProxy)
- `inst.beacon`: [0x829dC2b7E94B1954F0764E573f2E0d45Afa28199](https://etherscan.io/address/0x829dC2b7E94B1954F0764E573f2E0d45Afa28199) (Sky PAU Beacon)
- `inst.controller`: [0x37F628D95ceC5aDA038A1cca734573dbcb79d1cB](https://etherscan.io/address/0x37F628D95ceC5aDA038A1cca734573dbcb79d1cB) (Test Halo Controller)
- `inst.rateLimits`: [0x372d6D3f411039B2341203EAB3CCC89D799aC0AE](https://etherscan.io/address/0x372d6D3f411039B2341203EAB3CCC89D799aC0AE) (Test Halo RateLimits)
- `integrationIds`: [bytes32("NFAT_HALO_FACET")]

###### Initialize and Authorize the Test Halo AdministeredAgent

- Call [AdministeredAgentInit.init](https://github.com/sky-ecosystem/pau-administered-agent/blob/6d096227873fbf8a854ca816973fde9378681c6d/deploy/AdministeredAgentInit.sol#L62) with:
  - `agent`: [0x1BbfC98a7d11E007CFA4119f8014Df42A4D55577](https://etherscan.io/address/0x1BbfC98a7d11E007CFA4119f8014Df42A4D55577) (Test Halo AdministeredAgent)
  - `p.admins`: [] (no additional admins)
  - `p.actors`: [0xfc6C70F76143565989385aB6B7F5acFa351c04e5](https://etherscan.io/address/0xfc6C70F76143565989385aB6B7F5acFa351c04e5) (ALM Relayer Safe)
  - `p.grantors`: []
  - `p.revokers`: [0xAc18FBCA42aC8cE3A22a5B057c88A877AAB38DFd](https://etherscan.io/address/0xAc18FBCA42aC8cE3A22a5B057c88A877AAB38DFd) (ALM Freezer Safe)
- Call [PAUInit.addAllocator](https://github.com/sky-ecosystem/diamond-pau/blob/b0b7efd0d56f83b4543381750283fb77c718d3e5/deploy/PAUInit.sol#L174) to grant `ALLOCATOR_ROLE` on Test Halo AccessControls with:
  - `inst`: the newly initialized PAU
  - `agent`: [0x1BbfC98a7d11E007CFA4119f8014Df42A4D55577](https://etherscan.io/address/0x1BbfC98a7d11E007CFA4119f8014Df42A4D55577) (Test Halo AdministeredAgent)

###### Configure Test Halo Issuance and Repayment

- Call [nfatHalo_setMaxAnnualGrowthRate(facility, maxAnnualGrowthRate)](https://github.com/sky-ecosystem/diamond-pau/blob/b0b7efd0d56f83b4543381750283fb77c718d3e5/src/facets/nfat-halo/INFATHaloController.sol#L8) on Test Halo Controller at [0x37F628D95ceC5aDA038A1cca734573dbcb79d1cB](https://etherscan.io/address/0x37F628D95ceC5aDA038A1cca734573dbcb79d1cB) with:
  - `facility`: [0x02Cb9629B0806b11202C59433eCe4e664C521128](https://etherscan.io/address/0x02Cb9629B0806b11202C59433eCe4e664C521128) (Test NFAT Facility)
  - `maxAnnualGrowthRate`: **0.2e18 WAD** (20%)
- Call [setRateLimitData(key, maxAmount, slope)](https://github.com/sky-ecosystem/diamond-pau/blob/b0b7efd0d56f83b4543381750283fb77c718d3e5/src/RateLimits.sol#L62) on Test Halo RateLimits at [0x372d6D3f411039B2341203EAB3CCC89D799aC0AE](https://etherscan.io/address/0x372d6D3f411039B2341203EAB3CCC89D799aC0AE) for NFAT issuance with:
  - `key`: `0x1b3adcdc77e43fd4c06a965d4563cdb2e9c758e7c3320092a9be7313f33a48c7`
  - [`maxAmount`](https://sky-atlas.io/#8b5f1ffd-9dfd-4aa0-8fc2-638a79d9fadb): **5_000_000e18** (5,000,000 USDS)
  - [`slope`](https://sky-atlas.io/#ae8674bc-44ac-4b95-b5df-c6322a1d6e9a): **1,000,000 USDS / 1 day**
  - Key getter [`nfatHalo_getIssueRateLimitKey(facility, to)`](https://github.com/sky-ecosystem/diamond-pau/blob/b0b7efd0d56f83b4543381750283fb77c718d3e5/src/facets/nfat-halo/INFATHaloController.sol#L39) on the Test Halo Controller with:
    - `facility`: [0x02Cb9629B0806b11202C59433eCe4e664C521128](https://etherscan.io/address/0x02Cb9629B0806b11202C59433eCe4e664C521128) (Test NFAT Facility)
    - `to`: [0x6d370e359e9cbd0Fd35Bb38fAF705D84238CB884](https://etherscan.io/address/0x6d370e359e9cbd0Fd35Bb38fAF705D84238CB884) (Osero ALMProxy)
- Call [setRateLimitData(key, maxAmount, slope)](https://github.com/sky-ecosystem/diamond-pau/blob/b0b7efd0d56f83b4543381750283fb77c718d3e5/src/RateLimits.sol#L62) on Test Halo RateLimits at [0x372d6D3f411039B2341203EAB3CCC89D799aC0AE](https://etherscan.io/address/0x372d6D3f411039B2341203EAB3CCC89D799aC0AE) for USDS principal repayment with:
  - `key`: `0x52fd2c3f2939dbfc437a1bfc33c0ec043b8e0b62ddd3ca514f8d571a9b8d784e`
  - [`maxAmount`](https://sky-atlas.io/#8b5f1ffd-9dfd-4aa0-8fc2-638a79d9fadb): **50_000_000e18** (50,000,000 USDS)
  - [`slope`](https://sky-atlas.io/#ae8674bc-44ac-4b95-b5df-c6322a1d6e9a): **50,000,000 USDS / 1 day**
  - Key getter [`nfatHalo_getRepayPrincipalRateLimitKey(facility, gem)`](https://github.com/sky-ecosystem/diamond-pau/blob/b0b7efd0d56f83b4543381750283fb77c718d3e5/src/facets/nfat-halo/INFATHaloController.sol#L49) on the Test Halo Controller with:
    - `facility`: [0x02Cb9629B0806b11202C59433eCe4e664C521128](https://etherscan.io/address/0x02Cb9629B0806b11202C59433eCe4e664C521128) (Test NFAT Facility)
    - `gem`: [0xdC035D45d973E3EC169d2276DDab16f1e407384F](https://etherscan.io/address/0xdC035D45d973E3EC169d2276DDab16f1e407384F) (USDS)
- Call [setRateLimitData(key, maxAmount, slope)](https://github.com/sky-ecosystem/diamond-pau/blob/b0b7efd0d56f83b4543381750283fb77c718d3e5/src/RateLimits.sol#L62) on Test Halo RateLimits at [0x372d6D3f411039B2341203EAB3CCC89D799aC0AE](https://etherscan.io/address/0x372d6D3f411039B2341203EAB3CCC89D799aC0AE) for USDS interest repayment with:
  - `key`: `0x4e9d99704b5f09052f571cd68857ba0c4a95f8d7549e01d1615a741ca0b49ad0`
  - [`maxAmount`](https://sky-atlas.io/#8b5f1ffd-9dfd-4aa0-8fc2-638a79d9fadb): **1_000_000e18** (1,000,000 USDS)
  - [`slope`](https://sky-atlas.io/#ae8674bc-44ac-4b95-b5df-c6322a1d6e9a): **1,000,000 USDS / 1 day**
  - Key getter [`nfatHalo_getRepayInterestRateLimitKey(facility, gem)`](https://github.com/sky-ecosystem/diamond-pau/blob/b0b7efd0d56f83b4543381750283fb77c718d3e5/src/facets/nfat-halo/INFATHaloController.sol#L44) on the Test Halo Controller with:
    - `facility`: [0x02Cb9629B0806b11202C59433eCe4e664C521128](https://etherscan.io/address/0x02Cb9629B0806b11202C59433eCe4e664C521128) (Test NFAT Facility)
    - `gem`: [0xdC035D45d973E3EC169d2276DDab16f1e407384F](https://etherscan.io/address/0xdC035D45d973E3EC169d2276DDab16f1e407384F) (USDS)

###### Initialize the Test NFAT Facility

Call [NFATInit.init](https://github.com/sky-ecosystem/nfat/blob/fa089fe0507fdc2c369562ae0d6ee262fb128a0e/deploy/NFATInit.sol#L45) with:

- `facility_`: [0x02Cb9629B0806b11202C59433eCe4e664C521128](https://etherscan.io/address/0x02Cb9629B0806b11202C59433eCe4e664C521128) (Test NFAT Facility)
- `cfg.gem`: [0xdC035D45d973E3EC169d2276DDab16f1e407384F](https://etherscan.io/address/0xdC035D45d973E3EC169d2276DDab16f1e407384F) (USDS)
- `cfg.name`: "Pilot Test Allocation"
- `cfg.symbol`: "$PTA"
- `cfg.almProxy`: [0xBEE5C2E8436e9834e6890A528E5B294D93b2Eec7](https://etherscan.io/address/0xBEE5C2E8436e9834e6890A528E5B294D93b2Eec7) (Test Halo ALMProxy)
- `cfg.identityNetwork`: address(0)
- `cfg.baseURI`: ""
- `cfg.freezers`: [0xAc18FBCA42aC8cE3A22a5B057c88A877AAB38DFd](https://etherscan.io/address/0xAc18FBCA42aC8cE3A22a5B057c88A877AAB38DFd) (ALM Freezer Safe)

###### Authorize the PAS Configurator

Call [PASAuthorizeInPAU.authorize](https://github.com/sky-ecosystem/pas/blob/947e71cd5dbaaf9c5b3840dd1b23e8e99d9a564d/deploy/PASAuthorizeInPAU.sol#L43) to grant `DEFAULT_ADMIN_ROLE` on Test Halo AccessControls and RateLimits with:

- `configurator` = [0xb7E61Df6CAb0A51E9A5dab1A7DD3f942dDe5b929](https://etherscan.io/address/0xb7E61Df6CAb0A51E9A5dab1A7DD3f942dDe5b929) (PAS Configurator)
- `accessControls` = [0x241c83227a30D5C28Ab8641F99B2708ffb8B11e7](https://etherscan.io/address/0x241c83227a30D5C28Ab8641F99B2708ffb8B11e7) (Test Halo AccessControls)
- `rateLimits` = [0x372d6D3f411039B2341203EAB3CCC89D799aC0AE](https://etherscan.io/address/0x372d6D3f411039B2341203EAB3CCC89D799aC0AE) (Test Halo RateLimits)

### Prime Agent Proxy Spells

If this executive proposal passes, then the Spark proxy spell with address [`0x369179a14F5911DFD5EA84893D39b3BD66dC6e64`](https://etherscan.io/address/0x369179a14F5911DFD5EA84893D39b3BD66dC6e64) and codehash `0xa79fa12f9c40f212c2e23ae31a045041e22babea4520f92a234c845ee53af6f7` will be whitelisted in the [Spark StarGuard](https://etherscan.io/address/0x6605aa120fe8b656482903E7757BaBF56947E45E).

If this executive proposal passes, then the Osero proxy spell with address [`0x23746C0C71a05428a59f4EF05dd45671E1f46d06`](https://etherscan.io/address/0x23746C0C71a05428a59f4EF05dd45671E1f46d06) and codehash `0x343a3665092e8d32e9b73a7bd1b5f497c7547c4adc6f77152f09ae1129cb304b` will be whitelisted in the [Osero StarGuard](https://etherscan.io/address/0xBfA2D1dA838E55A74c61699e164cDFF8cF0cF0e2).

#### Spark Proxy Spell

The Pull Request for the Spark proxy spell can be viewed [here](https://github.com/sparkdotfi/spark-spells/pull/213).

##### [Ethereum] Spark Savings - Segregate Spark Savings USDT (spUSDT) from the Spark Liquidity Layer to Its Own Diamond PAU

- **Authorization**: [Spark Snapshot Poll](https://snapshot.org/#/s:sparkfi.eth/proposal/0x3cbcaa49797502d27203d7c9c07091a20949a50ec98413440cd40a2de9e8eaf2)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-3-2026-proposed-changes-to-spark-for-upcoming-spell/28472)

If this executive proposal passes, then the Spark proxy spell will move spUSDT into its own Diamond PAU and back it with sUSDS through the following actions:

- Register the required facets on the Spark Beacon by calling:
  - `BeaconConfig.setSwapAssetIntegration(Ethereum.SPARK_BEACON, Ethereum.SWAP_ASSET_FACET)`
  - `BeaconConfig.setLayerZeroIntegration(Ethereum.SPARK_BEACON, Ethereum.LAYERZERO_FACET)`
- Enable integrations by calling `SPUSDT_PAU_CONTROLLER.updateIntegrations(["LAYER_ZERO_FACET", "SWAP_ASSET_FACET"])`
- Move `TAKER` and `SETTER` on spUSDT by calling:
  - `grantRole(TAKER_ROLE, SPUSDT_PAU_ALM_PROXY)`
  - `revokeRole(TAKER_ROLE, Ethereum.ALM_PROXY)`
  - `grantRole(SETTER_ROLE, Ethereum.SPARK_ADMINISTERED_AGENT)`
  - `revokeRole(SETTER_ROLE, Ethereum.ALM_PROXY_FREEZABLE)`
- Set spUSDT PAU LayerZero recipients by calling:
  - `SPUSDT_PAU_CONTROLLER.layerZero_setRecipient(30110, bytes32(uint256(uint160(Arbitrum spUSDT PAU ALM Proxy))))`
  - `layerZero_setRecipient(30274, bytes32(uint256(uint160(XLayer.ALM_PROXY))))`
- Zero the SLL keys by calling `setRateLimitData(key, 0, 0)` on the [Spark Liquidity Layer ALM Rate Limits](https://etherscan.io/address/0x7A5FD5cf045e010e62147F065cEAe59e5344b188):
  - spUSDT take, `0x0335f36b87501deed8fd62dd9d0a4b0c149568bf2a7e3dc2ffb0920a60d5ba46`, from unlimited
  - USDT transfer to spUSDT, `0xe3efee79202351ad64bb73712079e37726f09bcdd2010725adb10a4b569deb93`, from unlimited
  - USDT over LayerZero to 30110, `0xba173d875b495d25b0833f1755e783ed5a84785695937e499f2f53ec1e3e1937`, from 5,000,000 maximum and about 50,000,000 per day
  - USDT over LayerZero to 30274, `0x6772b00614d0e1404832a92273072240560c99d697675853061745ca6a374793`, from 5,000,000 maximum and about 100,000,000 per day
- Transfer sUSDS backing to the spUSDT PAU by calling:
  - `Ethereum.ALM_PROXY.grantRole(CONTROLLER, SPARK_PROXY)`
  - `Ethereum.ALM_PROXY.doCall(sUSDS, transfer(SPUSDT_PAU_ALM_PROXY, sUSDS.convertToShares(spUSDT.assetsOutstanding() * 1e12)))`
  - `Ethereum.ALM_PROXY.revokeRole(CONTROLLER, SPARK_PROXY)`
  - The amount is read in the payload at execution

##### [Arbitrum] Spark Savings - Segregate Spark Savings USDT (spUSDT) from the Spark Liquidity Layer to Its Own Diamond PAU

- **Authorization**: [Spark Snapshot Poll](https://snapshot.org/#/s:sparkfi.eth/proposal/0x288d28415e2528df44c1fe7fecc4df6a44c839b0f62045a62aaee35281495f20)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-3-2026-proposed-changes-to-spark-for-upcoming-spell/28472)

If this executive proposal passes, then the Spark proxy spell will move spUSDT on Arbitrum to its own DPAU through the following actions:

- Move `TAKER` and `SETTER` on [spUSDT](https://arbiscan.io/address/0x45d91340B3B7B96985A72b5c678F7D9e8D664b62) by calling:
  - `grantRole(TAKER_ROLE, SPUSDT_PAU_ALM_PROXY)`
  - `revokeRole(TAKER_ROLE, Arbitrum.ALM_PROXY)`
  - `grantRole(SETTER_ROLE, Arbitrum.SPARK_ADMINISTERED_AGENT)`
  - `revokeRole(SETTER_ROLE, Arbitrum.ALM_PROXY_FREEZABLE)`
- Zero the moved legacy keys by calling `setRateLimitData(key, 0, 0)` on the Arbitrum ALM Rate Limits for:
  - spUSDT take `0x848f12eb0a19b9a33294615f6ba284a2f74a1d98d218fec1ce52f19e106c9ac2`
  - USDT0 transfer to spUSDT `0xa55538975929472a1a221101825aabfc029a2d978dc641996bb2804531e2b200`
  - USDT0 LayerZero to 30101 `0x23f1cd7ca8ed176a38e51e824f90a46b2fe2bd4257f06fc61ab930ecd67fea64`
- Make the Arbitrum Spark Planner Administered Agent the only actor on the existing [Arbitrum PAU Administered Agent](https://arbiscan.io/address/0x0745aae633E8318a063D383791bCc0d8C82F46C6) by calling:
  - `addActor(Arbitrum.PLANNER_ADMINISTERED_AGENT)`
  - `removeActor(Arbitrum.ALM_RELAYER_MULTISIG)`
  - `removeActor(Arbitrum.PLANNER_WALLET)`

##### [X Layer] Spark Savings - Point spUSDT's LayerZero Route to Ethereum at the Ethereum spUSDT DPAU

- **Authorization**: [Spark Snapshot Poll](https://snapshot.org/#/s:sparkfi.eth/proposal/0x097831cb52e6a9287a0d9f47b21de99b194d0846320585f7f29d4a35a2dd29a1)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-3-2026-proposed-changes-to-spark-for-upcoming-spell/28472)

If this executive proposal passes, then the Spark proxy spell will point spUSDT's LayerZero route to Ethereum at the spUSDT PAU through the following actions:

- Set LayerZero recipient by calling `XLayer.ALM_CONTROLLER.setLayerZeroRecipient(30101, bytes32(uint256(uint160(Ethereum spUSDT PAU ALM Proxy))))`, from the Ethereum Spark Liquidity Layer ALM Proxy

##### [Ethereum] SparkLend - Claim Accrued SparkLend Reserves and Route Them to the Spark Liquidity Layer and the Spark Operations Multisig

- **Authorization**: [Sky Atlas](https://sky-atlas.io/#ea73f176-0b94-4e93-b1ee-ca498ac5a6c6)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-3-2026-proposed-changes-to-spark-for-upcoming-spell/28472)

If this executive proposal passes, then the Spark proxy spell will claim accrued SparkLend reserves. Stablecoin reserves will be routed to the [Spark Liquidity Layer's Ethereum ALM Proxy](https://etherscan.io/address/0x1601843c5E9bC251A3272907010AFa41Fa18347E), while other claimed reserves will be sent to the [Spark Operations Multisig](https://etherscan.io/address/0x2E1b01adABB8D4981863394bEa23a1263CBaeDfC). The amounts will depend on reserves accrued at execution.

##### [Ethereum] Spark Treasury - Transfer USDS to the Buyback Executor to Fund SPK Buybacks

- **Authorization**: [Sky Atlas](https://sky-atlas.io/#dfa483c7-5adb-480e-9f82-c97cf4d0f74e)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-3-2026-proposed-changes-to-spark-for-upcoming-spell/28472)

If this executive proposal passes, then the Spark proxy spell will transfer **2,681,519 USDS** from the [Spark SubProxy](https://etherscan.io/address/0x3300f198988e4C9C63F75dF86De36421f06af8c4) to the [Spark Operations Multisig](https://etherscan.io/address/0x2E1b01adABB8D4981863394bEa23a1263CBaeDfC) for SPK buybacks.

##### [Base] Spark Liquidity Layer - Raise the CCTP V2 Rate Limit for USDC Sent from Base to Ethereum

- **Authorization**: [Spark Snapshot Poll](https://snapshot.org/#/s:sparkfi.eth/proposal/0xabde0f78f58d6c910c0160507680abf9ced827e5f6dea9bc6a227b1d677c9a1f)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-3-2026-proposed-changes-to-spark-for-upcoming-spell/28472)

If this executive proposal passes, then the Spark proxy spell will increase the CCTP V2 [rate limit](https://sky-atlas.io/#8efb0a11-b798-48eb-af19-f65b38f039b5) for USDC sent from Base to Ethereum as follows:

- `maxAmount`: **25 million USDC**
- `slope`: **100 million USDC per day**

##### [Ethereum] Spark Liquidity Layer - Add a Diamond PAU Controller With Swap Asset Facet to the Spark Liquidity Layer ALM Proxy

- **Authorization**: [Spark Snapshot Poll](https://snapshot.org/#/s:sparkfi.eth/proposal/0xe06fa91d24ed8062f5295073697c01613020b4d4eeb36c0f6c995530a94c5206)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-3-2026-proposed-changes-to-spark-for-upcoming-spell/28472)

If this executive proposal passes, then the Spark proxy spell will add a new DPAU Controller with SwapAssetFacet to the SLL ALM Proxy through the following actions:

- Enable `SwapAssetFacet` on the swap controller by calling `Ethereum.SLL_PAU_CONTROLLER.updateIntegrations(["SWAP_ASSET_FACET"])`
- Add the swap controller to the Spark Liquidity Layer ALM Proxy by calling `Ethereum.ALM_PROXY.grantRole(CONTROLLER, Ethereum.SLL_PAU_CONTROLLER)`
- Authorize the Sky PAS Configurator on the swap controller by calling:
  - `Ethereum.SLL_PAU_ACCESS_CONTROLS.grantRole(DEFAULT_ADMIN_ROLE, PAS_CONFIGURATOR)` with [PAS_CONFIGURATOR](https://etherscan.io/address/0xb7E61Df6CAb0A51E9A5dab1A7DD3f942dDe5b929)
  - `Ethereum.SLL_PAU_RATE_LIMITS.grantRole(DEFAULT_ADMIN_ROLE, PAS_CONFIGURATOR)` with [PAS_CONFIGURATOR](https://etherscan.io/address/0xb7E61Df6CAb0A51E9A5dab1A7DD3f942dDe5b929)

##### [Ethereum] Spark Treasury - Fund a Spark Assets Foundation Strategic Investment

- **Authorization**: [Spark Snapshot Poll](https://snapshot.box/#/s:sparkfi.eth/proposal/0x54da1c4607e67aac0b74bc8b1f9f510d832e14a56c50a0432cb755151f790dec), [SAEP26](https://snapshot.org/#/s:sparkfi.eth/proposal/0x83e26b8f0389e5584618587148036103c03ca166bbbcaf6aae0eb54cf5a5bf89)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-3-2026-proposed-changes-to-spark-for-upcoming-spell/28472/9)

If this executive proposal passes, then the Spark proxy spell will transfer **5 million USDS** from the [Spark SubProxy](https://etherscan.io/address/0x3300f198988e4C9C63F75dF86De36421f06af8c4) to the [Spark Long-Term Treasury Multisig](https://etherscan.io/address/0x46dce51a3f4cbEa91F3A1BBD48Ca5079397d5847) to fund a Spark Assets Foundation strategic investment.

##### [Ethereum] Spark Savings - Increase LayerZero Rate Limit for USDT Sent from the Ethereum spUSDT DPAU to X Layer

- **Authorization**: [Spark Snapshot Poll](https://snapshot.box/#/s:sparkfi.eth/proposal/0xe5ce326652237b01330131d3b5ef2dd682c5be506a59a63474a3af053969c2df)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-3-2026-proposed-changes-to-spark-for-upcoming-spell/28472/2#p-108057-proposed-actions-11)

If this executive proposal passes, then the Spark proxy spell will increase the LayerZero rate limit for USDT sent from the Ethereum spUSDT DPAU to X Layer through the following action:

- Raise the spUSDT PAU LayerZero limit to X Layer by calling:
  - `SPUSDT_PAU_RATE_LIMITS.setRateLimitData(getTransferRateLimitKey(Ethereum.USDT_OFT, USDT_OFT.peers(30274), 30274, USDT), 10_000_000e6, 100_000_000e6 / 1 days)`
    - `maxAmount`: **10,000,000 USDT**
    - `slope`: **100,000,000 USDT per day** (1,157,407,407 per second)
    - Key `0x3588d8d5b032013d7ec8b1270acc68c8ec5736cd4319fb235cb206abd62c7dcf`, with peers(`30274`) the [X Layer USDT0 OFT adapter](https://www.oklink.com/xlayer/address/0x94BCCa6bdfd6A61817Ab0E960bFedE4984505554)

#### Osero Proxy Spell

The Pull Request for the Osero proxy spell can be viewed [here](https://github.com/osero-io/osero-spells/pull/10).

##### [Ethereum] Enable USDS Transfers to the Test NFAT Facility ALM Proxy

- **Authorization**: [Governance Poll ID 1659](https://vote.sky.money/polling/QmcSj3Aa)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-3-2026-proposed-changes-to-osero-for-upcoming-spell/28433)

If this executive proposal passes, then the Osero proxy spell will enable USDS transfers to the Test NFAT Facility ALM Proxy through the following actions:

- Enable the Transfer Asset integration on the Osero Controller by calling `Controller.updateIntegrations(bytes32[] ids)` with:
  - `id`: 0x5452414e534645525f41535345545f4641434554000000000000000000000000 (bytes32("TRANSFER_ASSET_FACET"))
- Set the USDS transfer [rate limit](https://sky-atlas.io/#8efb0a11-b798-48eb-af19-f65b38f039b5) to the Test NFAT Facility ALM Proxy to the following values:
  - `maxAmount`: **1 million USDS**
  - `slope`: **1 million USDS per day**

##### [Ethereum] Onboard the Test NFAT Facility

- **Authorization**: [Governance Poll ID 1659](https://vote.sky.money/polling/QmcSj3Aa)
- **Proposal**: [Prime Technical Scope](https://forum.skyeco.com/t/december-3-2026-proposed-changes-to-osero-for-upcoming-spell/28433)

If this executive proposal passes, then the Osero proxy spell will onboard the Test NFAT Facility through the following actions:

- Enable the NFAT Prime integration on the Osero Controller by calling `Controller.updateIntegrations(bytes32[] ids)` with:
  - `id`: 0x4e4641545f5052494d455f464143455400000000000000000000000000000000 (bytes32("NFAT_PRIME_FACET"))
- Set the subscribe [rate limit](https://sky-atlas.io/#8efb0a11-b798-48eb-af19-f65b38f039b5) for the Test NFAT Facility to the following values:
  - `maxAmount`: **5 million USDS**
  - `slope`: **1 million USDS per day**
- Set the withdraw rate limit for the Test NFAT Facility to:
  - `maxAmount`: **Unlimited**
- Set the collect rate limit for the Test NFAT Facility to:
  - `maxAmount`: **Unlimited**

## Review

Community debate on these topics can be found on the Sky [Governance forum](https://forum.skyeco.com/). Please review any linked threads to inform your position before voting.

---

## Resources

Additional information about the Governance process can be found in the [Operational Manual](https://manual.makerdao.com).

To add current and upcoming votes to your calendar, please see the [Sky Governance Calendar](https://manual.makerdao.com/makerdao/calendars/governance-calendar).

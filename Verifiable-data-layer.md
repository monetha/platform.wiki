
- [Abstract](#abstract)
- [Design](#design)
  - [Actors](#actors)
    - [Passport owner](#passport-owner)
    - [Fact provider](#fact-provider)
    - [Data requester](#data-requester)
  - [Smart contracts](#smart-contracts)
    - [Passport logic](#passport-logic)
    - [Passport logic registry](#passport-logic-registry)
    - [Passport](#passport)
    - [Passport factory](#passport-factory)
    - [Facts provider registry](#facts-provider-registry)
- [Installation and usage](#installation-and-usage)
- [Use cases and Applications](#use-cases-and-applications)

## Abstract

Monetha's Platform verifiable data layer is designed in a way that enables users and companies to securely exchange and manage their data.

Verifiable data layer enables to:

- handle private data: encryptions, exchange/transfer;
- verify source of the data prior exchange of data;
- granular access to stored data and it's exchange;
- agility of stored data strucutures;

## Design

We've created a decetranlization and cryptography driven design in order to achieve the following:

- censorship resistance for all network participants. Owner of his digital identity controls write permission and access to private data stored
- transparency making any kind of miss-use easily detectable
- logic of smart contracts is upgradeable
- usage of the verifiable data layer is user and developer friendly

### Actors

#### Passport owner

An entity that has an incentive to establish a censorship resistant representation of trustworthiness. Depending on the use case, the motivation can differ: get access to services (loan, rent a house, etc.), prove the credibility of previous deals, monetize valuable information, enforce certain behavior, and so on. He is the one who is handling the Passport aka **data storage**.

Types of Passports:

- Person - employee, application user
- Item - colelctibles, assets, properties
- Legal entity

Key features:

- Passport storage can contain either public or private data that is provided on behalf of [Facts Providers](#fact-provider).
- Passport owner controls access to private data points via approving read requests.
- Private data stored off-chain

#### Fact provider

A third party that is willing to provide some information about a Passport in a permissionless manner from the content perspective.

Key features:

- Provided data can be either stored as public or sensitive data.
- Fact provider can be a [Data requester](#data-requester) at the same time in case if he is providing smart/aggregated insights on already existing data in the passport.

#### Data requester

Anyone who has an incentive to get access to public or private facts (e.g. extended reviews, if above certain age, if in the country) or calculated insights by Smart Facts Providers (e.g. a social score calculated based on public and private facts).

Key features:

- Can drive Passport owners incentive to share private data by staking amount of tokens when requesting data
- Can start a dispute in case if data could not be decrypted

### Smart contracts

The main idea behind our implementation is that the **Passport** is the **data storage** owned by users. However all passports share the same contract that handles the logic aka **PassportLogic**.

All the methods of the passport logic contract are executed in the context of the passport contract using its storage.

Implemented model:

                              ╔═══════════════════╗
          deploys             ║                   ║
    ┌─────passport────────────║  PassportFactory  ║
    │                         ║                   ║
    │                         ╚═══════════════════╝
    │                                   │
    │                           uses registry to
    │                          bind it to passport
    │                                   │
    │                                   ▼
    │                   ╔═══════════════════════════════╗
    │                   ║     PassportLogicRegistry     ║
    │                   ║  ┌─────────────────────────┐  ║
    │                   ║  │    versions mapping     │──╬────────────────────┬─────────────────────┐
    │                   ║  └─────────────────────────┘  ║                    │                     │
    │                   ║  ┌─────────────────────────┐  ║                  v0.1                  v0.2
    │          ┌────────╬─▶│ current passport logic  │──╬───┐                │                     │
    │          │        ║  └─────────────────────────┘  ║   │                │                     │
    │          │        ╚═══════════════════════════════╝   │      ╔═══════════════════╗ ╔═══════════════════╗
    │    gets current                                       │      ║                   ║ ║                   ║
    │      passport                                         └──────║   PassportLogic   ║ ║  PassportLogicV2  ║
    │        logic                                                 ║                   ║ ║                   ║
    │          │                                                   ╚═══════════════════╝ ╚═══════════════════╝
    │          │                                                             ▲
    │  ╔═══════╩══════╗                                                      │
    │  ║   Passport   ║                   delegate call                      │
    ├─▶║  (owner 1)   ║─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┤
    │  ╚═══════╦══════╝                                                      │
    │          │                                                             │
    │          │                                                             │
    │  ╔═══════╩══════╗                                                      │
    │  ║   Passport   ║                   delegate call                      │
    ├─▶║  (owner 2)   ║─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘
    │  ╚═══════╦══════╝                                                      │
    │          │
    │         ...                                                            │
    │          │
    │  ╔══════════════╗                                                      │
    │  ║   Passport   ║                   delegate call
    └─▶║  (owner N)   ║─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘
       ╚══════════════╝

Current implementation provides generic **key-value storage** structure which could be described with the following pseudo-code

```solidity
    // factProviderAddress - address of a fact provider
    // dataPointKey - byte32 representation of the data point key
    // dataPointValue - value of a supported data type
    mapping(factProviderAddress => mapping(dataPointKey, dataPointValue))
```

Currently supported data types:

- EVM Storage
  - Address
  - Uint
  - Int
  - Boolean
  - String
  - Bytes array
  - IPFS file reference
- Trascation Data
  - Bytes array

Each data type has a method for reading, modifing or deleting. While reading operation can be done by anyone. Modification and deletion operations are limited to a **fact provider** who initialized the **data point**.

Currently supported set of methods available dor different data types is defined in [`IPassportLogic`]([contracts/IPassportLogic.sol](https://github.com/monetha/reputation-contracts/blob/master/contracts/IPassportLogic.sol)).

#### Passport logic

[`PassportLogic`](contracts/PassportLogic.sol) contract defines upgradable behavior of `Passport` contract, assuming that each version will follow the storage structure of the previous one, but having the chance to add new behaviour and/or state variables.

Once the `PassportLogic` contract is created, it is registered in `PassportLogicRegistry` so that its logic could be reused later in all the passports that use this registry. Passport owner might decide to use different registry if the logic which is maintained and developed by Monetha does not meet owner's requirementes.

#### Passport logic registry
  
[`PassportLogicRegistry`](contracts/PassportLogicRegistry.sol) contract contains versioned registry of passport logic.
It allows to add new versions of passport logic and set one of the available versions as current, which will be used by all the passports.

The registry simplifies the upgrade of the passport logic, leaving it be transparent, and at the same time it does not restrict the passport owner in choosing a registry of passport logic.

#### Passport

[`Passport`](contracts/Passport.sol) is a contract owned by the passport owner. It behaves like proxy that delegates
calls (using `delegatecall`) to current passport logic implementation which is currently set in the `PassportLogicRegistry`.

Given the passport uses `delegatecall` to resolve the requested behaviors, the upgradable passport logic contract's state will be stored in the passport contract itself.

Passport owner is allowed to change the registry of passport logic, destroy passport or transfer ownership to the new 
owner (the ownership needs to be claimed).

#### Passport factory

[`PassportFactory`](contracts/PassportFactory.sol) contract allows anyone to deploy a new Reputation passport. To deploy a reputation passport one 
should call the passport factory's `createPassport()` method. During this call the passport factory deploys a new passport and binds it to the existing `PassportLogicRegistry` contract. It also emits `PassportCreated(address indexed passport, address indexed owner)` event that allows you to get the address of the deployed passport.

After the passport contract is deployed, the same account who called the passport factory's `createPassport()` method should additionally call the passport's `claimOwnership()` method to finalize the ownership transfer of the passport.

#### Facts provider registry

[`FactProviderRegistry`](contracts/FactProviderRegistry.sol) contract behaves like a naming system for the known fact providers.

It associates various information (like name, passport address, website) with the fact provider address. `factProviders` mapping should be used to get this information by the facts provider address:

```solidity
    struct FactProviderInfo {
        bool initialized;
        string name;
        address reputation_passport;
        string website;
    }

    mapping(address => FactProviderInfo) public factProviders;
```

## Installation and usage

## Use cases and Applications

If you want to dive in, check out our collection of [tutorials](/monetha/platform/wiki/Exmamples), which will help guide you through your explorations of Monetha Platform.

- Reputational identity
- Multi-party data exchange
- Transparent and transferable reputation

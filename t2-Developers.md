# DOCUMENTATIONS
## What is t2 ?
# MAJOR CONCEPTS

# MAJOR USE CASES

# t2 API
## Introduction
Welcome to the API docs for T2 World. We aim to highlight all the endpoints which are exposed on the public API and explain how to use them and what they return.
## API links

# t2 Smart Contracts
## Introduction
There are six contracts for T2 World.
## Modules
### TXT Contract
This contract is for TXT token. It's a ERC20 token.
### Governance Contract
This contract is for governance token. It's a ERC20 token.
### Passport Contract
This contract is for passport token. It's a ERC721 token.

    struct PassportDetail {
        address owner;
        string title;
        string detail; 
        // or fixed/unfixed
        uint reputation; 
        bool isActive;
    }

    using Counters for Counters.Counter;
   
    mapping(uint256 => PassportDetail) _passports;

    // TODO: should be private
    // uint256 _tokenId;
    Counters.Counter _tokenIds;
    uint256 _passportCount;


### Territory Contract
This contract is for territories in T2 World.

    struct Territory {
        string name;
        // TODO uint256 => uint16, maybe less gas
        uint256 id;
        address creator;
    }

    // TODO: id => uint256?
    uint256 _territoryId;
    // mapping(uint => Territory) _territories;
    Territory[] _territories;

    // address _owner;

### Item Contract
This contract is for items in T2 World.

    struct Version {
        // hh for hash
        string hh;
        uint256 time;
    }

    struct Item {
        uint256 id;
        // TODO uint => uint16, maybe less gas
        uint256 territory;
        string title;
        // string author;
        address author;
        bool isListed;
        bool isActive;
        Version[] versions;
        uint256 versionCount;
    }

    struct ItemVotingInfo {
        uint256 id;
        uint256 votingCount;
        uint256 votingWeight;
    }

    struct ItemStakeInfo {
        uint256 id;
        uint256 stakeWeight;
    }

    struct ReceiveInfo {
        address stakeHolder;
        uint256 receivedToken;
        uint256 shouldReceiveToken;
    }
    
    using Counters for Counters.Counter;
    
    Item[] _items;
    uint256 _itemCount = 0;
    // mapping(uint256 => Item) _items;

    // TODO: should be private
    // uint256 _itemId;
    Counters.Counter _itemIds;

### T2World Contract
This contract is for the public apis in T2 World.

    TXTContract _TXTContract;
    GovernanceContract _governanceContract;
    PassportContract _passportContract;

    //territories
    TerritoryContract _territoryContract;
    // address _territoryAddress;

    uint256 _territoryId;
    // mapping(uint => Territory) _territories;
    Territory[] _territories;

    //items
    ItemContract _itemContract;

    // users
    address[] users;

## Interfaces
### TXT Contract
### Governance Contract
### Passport Contract
### Territory Contract
### Item Contract
### T2World Contract

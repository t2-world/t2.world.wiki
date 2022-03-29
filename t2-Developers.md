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

我们总共为T2 World部署了六个合约，分别是TXT Contract、Passport Contract、Governance Contract、Territory Contract、Item Contract、T2 World Contract。
前三个合约是为了T2 World中的tokens，Territory Contract和Item Contract是分别用来记录Territory和Item详细信息的合约。T2 World是用来集中调用管理其它合约的总合约。

## TXT Contract
This contract is for TXT token. It's a ERC20 token.

这个是用来发布TXT Token的合约，使用的是ERC20协议。

## Governance Contract
This contract is for governance token. It's a ERC20 token.

这个是用来发布Governance Token的合约，使用的是ERC20协议。

## Passport Contract
This contract is for passport token. It's a ERC721 token.

这个是用来发布Passport Token的合约，这是个NFT合约，使用的是ERC721协议。



### createPassport

**function head**

    function createPassport(address sender, string memory title, string memory detail, uint reputation) public;

* parameters
    * sender 创建passport的用户的合约地址
    * title 新的passport的标题
    * detail 新的passport的详情
    * reputation the reputation of the new passport

**description**

the function receives the details of a new passport and create it.

### getPassports

**function head**

    function getPassports() view public returns(PassportDetail[] memory);

* returns
    * a list of all the passports.

**description**

返回所有的passport组成的列表。

## Territory Contract
This contract is for territories in T2 World.

### createTerritory

**function head**

    function createTerritory(address sender, string memory name) external returns(bool);

* prarameters
    * sender
    * name

**description**

// create a new territory

### hasTerrtory

**function head**
        
    function hasTerrtory(uint id) external returns(bool); 

* parameters
    * id

* returns
    * bool

**decription**
  
// return if there has a territory with this given id.

### getTerritory

**function head**
    
    function getTerritory(uint id) external returns(Territory memory);

* parameters
    * id

* returns
    * Territory

**description**

// get territory with the given id.

### getTerritoryList

**function head**

    function getTerritoryList() external returns(Territory[] memory);

* returns
    * list of all the territories

**description**

// get a list of all the territories.


## Item Contract
This contract is for items in T2 World.

### createItem

**function head**

     function createItem(uint256 territory, string memory title, address author, string memory hh) public;

* parameters
    * territory
    * title
    * author
    * hh

**description**

// create a new item.

### updateItem

**function head**

    function updateItem(uint256 id, string memory title, string memory hh) public;

* parameters
    * id
    * title
    * hh

**description**

// create a new item.

### getItem

**function head**
   function getItem(uint256 id) external returns(Item memory);

* parameters
    * id

* returns
    * Item

**description**

// get a item by the given id.
 
### getItemList

**function head**

    function getItemList() external returns(Item[] memory);

* returns
    * list of items

**description**

// get a list of all the items.

### getItemListByTerritory

**function head**

    function getItemListByTerritory(uint territory) external returns(Item[] memory);

* parameters 
    * territory

* returns
    * list of items by territory

**description**

// get a list of items by the given territory id.
        
### voting
       
**function head**

    function votingItem(address sender, uint256 itemId, uint256 votingToken) public;

* parameters
    * sender
    * itemId
    * votingToken

**description**

// voting tokens to a certain item.
 
### getVotingInfo

**function head**

    function getVotingInfo() view public returns(ItemVotingInfo[] memory) ;

* returns
    * list of ItemVotingInfo

**description**

// get the voting informations of all the items.

### stakeItem

**function head**

    function stakeItem(address sender, uint256 itemId, uint256 stakeToken) public;

* parameters
    * sender
    * itemId
    * stakeToken

**description**

// stake tokens to a certain item.

### getStakeInfo

**function head**

    function getStakeInfo() view public returns(ItemStakeInfo[] memory);

* returns
    * list of ItemStakeInfo

**description**

// get the stake informations of all the items.

### prepareReceiveTokens

**function head**

    function prepareReceiveTokens() public;

**description**

// calculate the tokens than all stakeholders should get.
        
**description

// get the stake informations of all the items.

### getReceiveInfo

**function head**

    function getReceiveInfo() view public returns(ReceiveInfo[] memory);

* returns
    * list of ReceiveInfo

**description

// get the receive informations of all the stakeholder.
        
### withDraw

**function head**

    function withDraw(address sender) public;

* parameters
    * sender

**description

// withdraw the token to the sender(user)
        

 // set the voting gate
        // TODO: change public to private
        function _setVotingGate(uint256 votingGate) external; 
        // get the voting gate
        // TODO: change public to private
        function _getVotingGate() external returns(uint256);

        // set the voting weight
        // TODO: change public to private
        function _setVotingWeight(uint256 votingWeight) external;
        // get the voting weight
        // TODO: change public to private
        function _getVotingWeight() external returns(uint256);


## T2World Contract
This contract is for the public apis in T2 World.

The three smart contracts for tokens. These is use to record the address of the smart contracts.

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

### data
**PassportDetail** 
PassportDetail struct is use to record the detail of passport.

结构体PassportDetail用来记录passport详情。

    struct PassportDetail {
        address owner;
        string title;
        string detail; 
        // or fixed/unfixed
        uint reputation; 
        bool isActive;
    }

_passports mapping record the detail of passport by id.

    // passport id => passport detail
    mapping(uint256 => PassportDetail) _passports;
    uint256 _passportCount;

use uitls Counter to make new passport token id.

    using Counters for Counters.Counter;
    // TODO: should be private
    // uint256 _tokenId;
    Counters.Counter _tokenIds;


    interface IPassportContract {
        // create new passport
        function createPassport(address sender, string memory title, string memory detail, uint reputation) external;
        // get a list of all the passports.
        function getPassports() external returns(PassportDetail[] memory);

    }

### Territory Contract

Territory struct is use to record the detail of territory.

    struct Territory {
        string name;
        // TODO uint256 => uint16, maybe less gas
        uint256 id;
        address creator;
    }

_territories array is use to record all the territories.

    // TODO: id => uint256?
    // mapping(uint => Territory) _territories;
    Territory[] _territories;

_territoryId is use to make new territory ID.

    uint256 _territoryId;
    // address _owner;


    interface ITerritoryContract {

        event callEventInTerritory(address sender, address origin, address from);

        // function createTerritory(string memory name) payable external returns(bool);
        // create a new territory
        function createTerritory(address sender, string memory name) external returns(bool);
        
        // return if there has a territory with this given id.
        function hasTerrtory(uint id) external returns(bool); 

        // get territory with the given id.
        function getTerritory(uint id) external returns(Territory memory);

        // get a list of all the territories.
        function getTerritoryList() external returns(Territory[] memory);
    }

### Item Contract

The Version is use to record the content of each item.

    struct Version {
        // hh for hash
        string hh;
        uint256 time;
    }

Item is use to record the detail of each Item.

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

The Item Voting Info is use to record 每个item的voting总数

    struct ItemVotingInfo {
        uint256 id;
        uint256 votingCount;
        uint256 votingWeight;
    }

ItemStakeInfo 用来记录每个Item的stake总数

    struct ItemStakeInfo {
        uint256 id;
        uint256 stakeWeight;
    }

ReceiveInfo 用来记录每个stakeHolder总共收到的token数量和可以收到但没认领的token数量。

    struct ReceiveInfo {
        address stakeHolder;
        uint256 receivedToken;
        uint256 shouldReceiveToken;
    }
    
_items array 用来记录所有的Item, _itemCount是item的总数.

    Item[] _items;
    uint256 _itemCount = 0;
    // mapping(uint256 => Item) _items;

use Counter to make new item ID.

    // TODO: should be private
    // uint256 _itemId;
    using Counters for Counters.Counter;
    Counters.Counter _itemIds;


    interface IItemContract {
        // events 
        event VotingItem(address sender, uint256 itemId, uint256 votingToken);

        event StakeItem(address sender, uint256 itemId, uint256 stakeToken);

        event PrepareReceive();

        event WithDraw(address sender);

        // create a new item.
        function createItem(uint256 territory, string memory title, address author, string memory hh) external;

        // update a item by the given id.
        function updateItem(uint256 id, string memory title, string memory hh) external;

        // get a item by the given id.
        function getItem(uint256 id) external returns(Item memory);

        // get a list of all the items.
        function getItemList() external returns(Item[] memory);

        // get a list of items by the given territory id.
        function getItemListByTerritory(uint territory) external returns(Item[] memory);
        
        // voting
        // set the voting gate
        // TODO: change public to private
        function _setVotingGate(uint256 votingGate) external; 
        // get the voting gate
        // TODO: change public to private
        function _getVotingGate() external returns(uint256);

        // set the voting weight
        // TODO: change public to private
        function _setVotingWeight(uint256 votingWeight) external;
        // get the voting weight
        // TODO: change public to private
        function _getVotingWeight() external returns(uint256);

        // voting tokens to a certain item.
        function votingItem(address sender, uint256 itemId, uint256 votingToken) external;

        // get the voting informations of all the items.
        function getVotingInfo() external returns(ItemVotingInfo[] memory) ;

        // stake tokens to a certain item.
        function stakeItem(address sender, uint256 itemId, uint256 stakeToken) external;

        // get the stake informations of all the items.
        function getStakeInfo() external returns(ItemStakeInfo[] memory);

        // calculate the tokens than all stakeholders should get.
        function prepareReceiveTokens() external;

        // get the receive informations of all the stakeholder.
        function getReceiveInfo() external returns(ReceiveInfo[] memory);

        // withdraw the token to the sender(user)
        function withDraw(address sender) external;
    }

### T2World Contract

t2 world的合约整合平台，

    interface IT2World {
    
        event callEventInT2World(address sender, address origin, address from);

        // Territory
        
        // create a new territory
        // function createTerritory(string memory name) payable external;
        function createTerritory(string memory name) external;
        // function createTerritoryBySender(string memory name) external;

        // get a list of all the territories
        function getTerritories() external returns(Territory[] memory);

        // Item
        // create a new item
        // function createItem(uint territory, string memory title, address author, string memory hash) external;
        function createItem(uint territory, string memory title, string memory hash) external;

        // update a item by the given id
        function updateItem(uint id, string memory title, string memory hash) external;

        function getItems() external returns(Item[] memory);

        function getItemsByTerritory(uint territory) external returns(Item[] memory);

        // Passport 
        function createPassport(string memory title, string memory detail, uint score) external;

        function getPassports() external returns(PassportDetail[] memory);

        // Voting
        function votingItem(uint256 itemId, uint256 votingToken) external;

        function getVotingInfo() external returns(ItemVotingInfo[] memory);

        // Stake
        function stakeItem(uint256 itemId, uint256 stakeToken) external;

        function getStatkeInfo() external returns(ItemStakeInfo[] memory);

        // Receive
        function prepareReceiveTokens() external;

        function getReceiveInfo() external returns(ReceiveInfo[] memory);

        function withDraw() external;

    }


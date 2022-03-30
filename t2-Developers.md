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
前三个合约是为了部署T2 World中的tokens：TXT、Passport、Governance Token。Territory Contract和Item Contract是分别用来记录Territory和Item详细信息以及业务逻辑的合约。T2 World是用来集中调用管理其它合约的总合约。

## TXT Contract
This contract is for TXT token. It's a ERC20 token.

这个是用来发布TXT Token的合约，采用的是ERC20协议。

## Governance Contract
This contract is for governance token. It's a ERC20 token.

这个是用来发布Governance Token的合约，采用的是ERC20协议。

## Passport Contract
This contract is for passport token. It's a ERC721 token.

这个是用来发布Passport Token的合约，这是个NFT合约，采用的是ERC721协议。



### createPassport

**function head**

    function createPassport(address sender, string memory title, string memory detail, uint reputation) public;

* parameters
    * sender 创建新passport的用户的合约地址
    * title 新passport的标题
    * detail 新passport的详情
    * reputation the reputation of the new passport

**description**

the function receives the details of a new passport and create it.
创建一个新的passport，

### getPassports

**function head**

    function getPassports() view public returns(PassportDetail[] memory);

* returns
    * a list of all the passports.

**description**

该方法返回一个所有的passport组成的列表。

## Territory Contract
This contract is for territories in T2 World.

### createTerritory

**function head**

    function createTerritory(address sender, string memory name) public returns(bool);

* prarameters
    * sender 创建者钱包地址
    * name 新territory名称

**description**

// create a new territory
该方法创建一个所有者为sender的新territory。

### hasTerrtory

**function head**
        
    function hasTerrtory(uint id) view public returns(bool); 

* parameters
    * id the of territory

* returns
    * bool 是否有该id的territory

**decription**
  
// return if there has a territory with this given id.
该函数判断是否已经存在该id的territory

### getTerritory

**function head**
    
    function getTerritory(uint id) view public returns(Territory memory);

* parameters
    * id the id of territory 

* returns
    * Territory territory的具体信息

**description**

// get territory with the given id.
该方法返回id对应的territory的详细信息

### getTerritoryList

**function head**

    function getTerritoryList() view public returns(Territory[] memory);

* returns
    * list of all the territories

**description**

// get a list of all the territories.
该方法返回一个包含说有territory的列表。

## Item Contract
This contract is for items in T2 World.

### createItem

**function head**

     function createItem(uint256 territory, string memory title, address author, string memory hh) public;

* parameters
    * territory id of territory
    * title 新item的title
    * author 新item的作者(creator)
    * hh 新item的内容hash值

**description**

// create a new item.
该方法创建一个作者为author的新item。

### updateItem

**function head**

    function updateItem(uint256 id, string memory title, string memory hh) public;

* parameters
    * id the id of a certain item
    * title new title of the item
    * hh item更新后的内容的hash值

**description**

// update a new item.
这个方法更新已有的item的title和内容。保存不同版本的内容hash值。

### getItem

**function head**

   function getItem(uint256 id) view public returns(Item memory);

* parameters
    * id the id of a certain item

* returns
    * Item item详细信息

**description**

// get a item by the given id.
该方法返回id对应的item的详细信息
 
### getItemList

**function head**

    function getItemList() view public returns(Item[] memory);

* returns
    * list of items 一个包含所有item的列表

**description**

// get a list of all the items.
该方法返回一个包含所有item的列表

### getItemListByTerritory

**function head**

    function getItemListByTerritory(uint territory) view public returns(Item[] memory);

* parameters 
    * territory the id of a certain territory

* returns
    * list of items by territory 一个包含该territory下所有item的列表

**description**

// get a list of items by the given territory id.
该方法返回一个包含给定territory下的所有item的列表
        
### votingItem
       
**function head**

    function votingItem(address sender, uint256 itemId, uint256 votingToken) public;

* parameters
    * sender 进行投票的用户钱包地址
    * itemId 投票的item id
    * votingToken 投给指定item的token数

**description**

// voting tokens to a certain item.
该方法对给定的item进行投票，并指定投票数
 
### getVotingInfo

**function head**

    function getVotingInfo() view public returns(ItemVotingInfo[] memory) ;

* returns
    * list of ItemVotingInfo 一个包含所有item投票信息的列表

**description**

// get the voting informations of all the items.
该方法返回一个包含所有item投票信息的列表

### stakeItem

**function head**

    function stakeItem(address sender, uint256 itemId, uint256 stakeToken) public;

* parameters
    * sender 进行item投资的用户钱包地址
    * itemId 进行投资的item id
    * stakeToken 投资的token数

**description**

// stake tokens to a certain item.
该方法对给定的item进行投资，并指定投资token数目

### getStakeInfo

**function head**

    function getStakeInfo() view public returns(ItemStakeInfo[] memory);

* returns
    * list of ItemStakeInfo 一个包含所有item投资信息的列表

**description**

// get the stake informations of all the items.
该方法返回一个包含所有item投资信息的列表

### prepareReceiveTokens

**function head**

    function prepareReceiveTokens() public;

**description**

// calculate the tokens than all stakeholders should get.
该方法对所有投资者应获取到的利息进行计算，但未提取给投资者

### getReceiveInfo

**function head**

    function getReceiveInfo() view public returns(ReceiveInfo[] memory);

* returns
    * list of ReceiveInfo 一个包含所有投资者获取利息信息的列表

**description**

// get the receive informations of all the stakeholder.
该方法返回一个包含所有投资者利息信息的列表
        
### withDraw

**function head**

    function withDraw(address sender) public;

* parameters
    * sender 用户钱包地址

**description**

// withdraw the token to the sender(user)
该方法给调用的用户提取可以提取但还未提取的利息
        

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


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
There are six contracts for T2 World. They are TXT Contract, Passport Contract, Governance Contract, Territory Contract, Item Contract and T2 World Contract. The first three contract were deployed for the tokens(TXT, Passport, Governanace) in T2 World. The Territory Contract is used to record  the details of the territories in T2 World. the Item Contract is used to record the details of the items in T2 World and the main business logic. The T2 World contract is a platform for managing other contracts.

我们总共为T2 World部署了六个合约，分别是TXT Contract、Passport Contract、Governance Contract、Territory Contract、Item Contract、T2 World Contract。
前三个合约是为了部署T2 World中的tokens：TXT、Passport、Governance Token。Territory Contract和Item Contract是分别用来记录Territory和Item详细信息以及业务逻辑的合约。T2 World是用来集中调用管理其它合约的总合约。

## TXT Contract
This contract is for the TXT token. It's a token of ERC20 protocol.

这个是用来发布TXT Token的合约，采用的是ERC20协议。

## Governance Contract
This contract is for governance token. It's a token of ERC20 protocol

这个是用来发布Governance Token的合约，采用的是ERC20协议。

## Passport Contract
This contract is for passport token. It's a token of ERC721 protocol.

这个是用来发布Passport Token的合约，这是个NFT合约，采用的是ERC721协议。



### createPassport

**function head**

    function createPassport(address sender, string memory title, string memory detail, uint reputation) public;

* parameters
    * sender: wallet address of the creator 
    * title: title of the new passport 
    * detail: detail of the new passport 
    * reputation: reputation of the new passport

**description**

this method add a new passport with the given parameters.

创建一个新的passport，

### getPassports

**function head**

    function getPassports() view public returns(PassportDetail[] memory);

* returns
    * a list of all passports.

**description**

this method returns a list of all passports.

该方法返回一个所有的passport组成的列表。

## Territory Contract
This contract is for territories in T2 World.

### createTerritory

**function head**

    function createTerritory(address sender, string memory name) public returns(bool);

* prarameters
    * sender: wallet address of the creator 
    * name: name of the new territory

**description**

this method add a new territory with the given parameters.

该方法创建一个所有者为sender的新territory。

### hasTerrtory

**function head**
        
    function hasTerrtory(uint id) view public returns(bool); 

* parameters
    * id: ID of a certain territory

* returns
    * a bool value(true or false)

**decription**
 
this method returns a bool value whether there is a territory of the given ID.

该函数判断是否已经存在该id的territory

### getTerritory

**function head**
    
    function getTerritory(uint id) view public returns(Territory memory);

* parameters
    * id: ID of a certain territory 

* returns
    * details of a territory
 
**description**

this method returns the details of a territory of the given ID.

该方法返回id对应的territory的详细信息

### getTerritoryList

**function head**

    function getTerritoryList() view public returns(Territory[] memory);

* returns
    * list of all territories

**description**

this method returns a list of all territories.

该方法返回一个包含说有territory的列表。

## Item Contract
This contract is for items in T2 World.

### createItem

**function head**

     function createItem(uint256 territory, string memory title, address author, string memory hh) public;

* parameters
    * territory: ID of a certain territory
    * title: title of the new item
    * author: wallet address of the creator
    * hh: hash key of the new content

**description**

this method add a new item with the given parameters.

该方法创建一个作者为author的新item。

### updateItem

**function head**

    function updateItem(uint256 id, string memory title, string memory hh) public;

* parameters
    * id: ID of a certain item
    * title: new title of the item
    * hh: new content hash key of the item 

**description**

this method update the title and content hash key of the item with the given ID.

这个方法更新已有的item的title和内容。保存不同版本的内容hash值。

### getItem

**function head**

   function getItem(uint256 id) view public returns(Item memory);

* parameters
    * id: ID of a certain item

* returns
    * details of the item

**description**

this method returns details of a certain item with the given ID.

该方法返回id对应的item的详细信息
 
### getItemList

**function head**

    function getItemList() view public returns(Item[] memory);

* returns
    * list of all items

**description**

this method returns a list of all items.

该方法返回一个包含所有item的列表

### getItemListByTerritory

**function head**

    function getItemListByTerritory(uint territory) view public returns(Item[] memory);

* parameters 
    * territory: ID of a certain territory

* returns
    * list containing all items under the territory

**description**

this method returns a list of all items under the given territory.

该方法返回一个包含给定territory下的所有item的列表
        
### votingItem
       
**function head**

    function votingItem(address sender, uint256 itemId, uint256 votingToken) public;

* parameters
    * sender: wallet address of the user 进行投票的用户钱包地址
    * itemId: ID of a certain item 投票的item id
    * votingToken token number of votes 投给指定item的token数

**description**

this method votes on a given item according to the specified number of votes.
该方法对给定的item进行投票，并指定投票数
 
### getVotingInfo

**function head**

    function getVotingInfo() view public returns(ItemVotingInfo[] memory) ;

* returns
    * a list containing all item voting information 

**description**

this method returns a list containing all item voting information.

该方法返回一个包含所有item投票信息的列表

### stakeItem

**function head**

    function stakeItem(address sender, uint256 itemId, uint256 stakeToken) public;

* parameters
    * sender: wallet address of the user
    * itemId: ID of a certain item 进行投资的item id
    * stakeToken: token number of the stake 投资的token数

**description**

this method stake to a item with the given ID.

该方法对给定的item进行投资，并指定投资token数目

### getStakeInfo

**function head**

    function getStakeInfo() view public returns(ItemStakeInfo[] memory);

* returns
    * a list containing all item stake information 一个包含所有item投资信息的列表

**description**

this method return a list containing all item stake information.

该方法返回一个包含所有item投资信息的列表

### prepareReceiveTokens

**function head**

    function prepareReceiveTokens() public;

**description**

this method calculate the tokens that every stakeholders should get.

该方法对所有投资者应获取到的利息进行计算，但未提取给投资者

### getReceiveInfo

**function head**

    function getReceiveInfo() view public returns(ReceiveInfo[] memory);

* returns
    * list of ReceiveInfo 一个包含所有投资者获取利息信息的列表

**description**

get the receive informations of all the stakeholder.

该方法返回一个包含所有投资者利息信息的列表
        
### withdraw

**function head**

    function withdraw(address sender) public;

* parameters
    * sender: wallet address of a user

**description**

this method withdraw the token to the sender(user).

该方法给调用的用户提取可以提取但还未提取的利息
        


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
    * sender the address of the creator 创建新passport的用户的合约地址
    * title the title of the new passport 新passport的标题
    * detail the detail of the new passport 新passport的详情
    * reputation the reputation of the new passport

**description**

this method add a new passport with the given parameters.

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

create a new territory

该方法创建一个所有者为sender的新territory。

### hasTerrtory

**function head**
        
    function hasTerrtory(uint id) view public returns(bool); 

* parameters
    * id the of territory

* returns
    * bool 是否有该id的territory

**decription**
  
return if there has a territory with this given id

该函数判断是否已经存在该id的territory

### getTerritory

**function head**
    
    function getTerritory(uint id) view public returns(Territory memory);

* parameters
    * id the id of territory 

* returns
    * Territory territory的具体信息

**description**

get territory with the given id.

该方法返回id对应的territory的详细信息

### getTerritoryList

**function head**

    function getTerritoryList() view public returns(Territory[] memory);

* returns
    * list of all the territories

**description**

get a list of all the territories.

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

create a new item.

该方法创建一个作者为author的新item。

### updateItem

**function head**

    function updateItem(uint256 id, string memory title, string memory hh) public;

* parameters
    * id the id of a certain item
    * title new title of the item
    * hh item更新后的内容的hash值

**description**

update a new item.

这个方法更新已有的item的title和内容。保存不同版本的内容hash值。

### getItem

**function head**

   function getItem(uint256 id) view public returns(Item memory);

* parameters
    * id the id of a certain item

* returns
    * Item item详细信息

**description**

get a item by the given id.

该方法返回id对应的item的详细信息
 
### getItemList

**function head**

    function getItemList() view public returns(Item[] memory);

* returns
    * list of items 一个包含所有item的列表

**description**

get a list of all the items.

该方法返回一个包含所有item的列表

### getItemListByTerritory

**function head**

    function getItemListByTerritory(uint territory) view public returns(Item[] memory);

* parameters 
    * territory the id of a certain territory

* returns
    * list of items by territory 一个包含该territory下所有item的列表

**description**

get a list of items by the given territory id.

该方法返回一个包含给定territory下的所有item的列表
        
### votingItem
       
**function head**

    function votingItem(address sender, uint256 itemId, uint256 votingToken) public;

* parameters
    * sender 进行投票的用户钱包地址
    * itemId 投票的item id
    * votingToken 投给指定item的token数

**description**

voting tokens to a certain item.

该方法对给定的item进行投票，并指定投票数
 
### getVotingInfo

**function head**

    function getVotingInfo() view public returns(ItemVotingInfo[] memory) ;

* returns
    * list of ItemVotingInfo 一个包含所有item投票信息的列表

**description**

get the voting informations of all the items.

该方法返回一个包含所有item投票信息的列表

### stakeItem

**function head**

    function stakeItem(address sender, uint256 itemId, uint256 stakeToken) public;

* parameters
    * sender 进行item投资的用户钱包地址
    * itemId 进行投资的item id
    * stakeToken 投资的token数

**description**

stake tokens to a certain item.

该方法对给定的item进行投资，并指定投资token数目

### getStakeInfo

**function head**

    function getStakeInfo() view public returns(ItemStakeInfo[] memory);

* returns
    * list of ItemStakeInfo 一个包含所有item投资信息的列表

**description**

get the stake informations of all the items.

该方法返回一个包含所有item投资信息的列表

### prepareReceiveTokens

**function head**

    function prepareReceiveTokens() public;

**description**

calculate the tokens than all stakeholders should get.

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
    * sender 用户钱包地址

**description**

withdraw the token to the sender(user)

该方法给调用的用户提取可以提取但还未提取的利息
        


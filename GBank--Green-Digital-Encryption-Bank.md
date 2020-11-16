## Introduction to GBank
GBank (all known as "global green energy autonomous community digital encryption Bank") is a set of DEFi protocols established on `Ethereum` (such as cToken mining protocol, pToken loan protocol, etc.) the main function of its establishment is to help the holders of digital assets obtain the appreciation of their digital assets on the `Ethereum` network through convenient operation. The whole process will be open, transparent and traceable. 

This is a completely decentralized digital asset Bank jointly managed and maintained by the community. It is also a new attempt of innovative digital finance, aiming at providing all holders of digital assets, it provides a transparent, traceable and secure decentralized distributed ledger. Its main functions are storage services and financial services, which are similar to providing bank-like financial services for digital asset users, including financial activities such as storage and interest, digital financial management, etc.

GBank's global green digital community allows users holding DGE tokens to vote on GBank's various financial agreements, various storage and lending rates, and the authorized DGE token address will review them, deployed and executed by the owner of the protocol.

***

## What is the underlying digital asset library?

The bottom layer of GBankThe digital asset library refers to the balance of all the digital assets， it owns public account books，which are in accordance with international accounting standards, namely:

> Digital Assets = digital assets and liabilities + digital assets with full ownership

> Digital Capital Liabilities = storage vouchers of various digital assets + digital certificates payable

> Digital assets with full ownership = own digital Capital + operating surplus

`mapping(bytes32=>uint) public view UnderlyAssetsBalance
mapping(bytes32=>uint) public view LiabilitesBalance
mapping(bytes32=>uint) public view OwnerAssetsBalance
mapping(bytes32=>uint) public view LPDeposityBalance
mapping(bytes32=>uint) public view PayableTokensBalance
mapping(bytes32=>uint) public view OwnerCapitalBalance
mapping(bytes32=>uint) public view ProfitsBalance`

GBank will also convert the income part of green energy entity assets with full ownership into digital assets and add them to the underlying digital asset library of GBank, thus increasing GBank's anti-risk capability.

All the physical assets used to join the underlying digital asset library of GBank are the physical assets on the LanChain node and are called by `web3.js`, it is convenient for users to see the actual operation status. It is also a brand-new attempt to effectively combine physical assets with digital assets, complement each other and promote each other. The following figure shows the running status of an entity asset:
![](https://cdn.nlark.com/yuque/0/2020/png/2585730/1600795857691-a636f46b-35bf-4940-8177-225d332f9881.png?x-oss-process=image%2Fresize%2Cw_733)

## What is a digital bonus pool

The so-called digital bonus pool ReservesBonus.sol refers to the operating profit of GBank, which will be distributed to the users who provide liquidity for GBank according to the deployed agreement, and will be distributed according to the duration and amount provided.

Dividend distribution will be implemented on a quarterly basis, and users will withdraw the dividends according to the dividends distributed in their own account books.

`mapping(bytes32=>uint) public view ReservesBonus`

## What is a mine pool
Mine pool is to reward those users who provide liquidity for GBank, so as to compensate users for the risk of impermanence loss that may be suffered by providing liquidity for GBank (Impermanent Loss Risk), and the formation of rewards in the mine pool is dynamically formed, which is according to the change of the total amount in the GBank liquidity asset pool. This design is mainly to avoid excessive depreciation currency price caused by inflation.

`mapping (bytes32=>uint) public view MiningPool`


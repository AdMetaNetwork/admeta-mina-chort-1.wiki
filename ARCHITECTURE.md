# ARCHITECTURE

## Basic Workflow

AdMeta is a privacy-preserving advertising platform tailored for Web3 and Metaverse. We offer customized advertising services without compromising user privacy.The workflow presented now is from Admeta. In Admeta's product, we have designed three different roles in total, namely advertiser, user, and publisher. They each constitute the three indispensable roles in the Admeta ecosystem, maintaining the benign operation of the entire advertising ecosystem.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3945c7ec-5316-4fb8-95bc-e14b63cb18cf/Untitled.png)

**Advertiser**

> Web3/Metaverse projects who are planning to promote their products on AdMeta.
> 

Advertisers pay a certain deposit to obtain the right to publish advertisements. After their ads are approved by Admeta, they can enter the advertising pool. Through user data matching, the ads can be accurately targeted to the audience and matched with users. Advertisers also bid for ad positions.

In this process, advertisers submit ads with specific tasks or rules, such as connecting their wallets, following official Twitter accounts, or completing NFT purchases in certain collections. Advertisers can also specify user groups as target audiences to maximize conversion rates. Because all of this occurs on the blockchain, all data (including conversion rates and other marketing KPIs) is transparent and traceable.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c7ac887c-b7dc-4958-8d8b-eef5323502f4/Untitled.png)

**Publisher**

> Web3/Metaverse content creators or land holders who monetize their properties/contents with AdMeta integration(in some circumstances, AdMeta acts as the publisher role)
> 

As a new role in recent years, web3 publishers have a large number of users and high-quality advertising positions compared to traditional web2 advertising publishers, but they lack advertising resources and information sources. AdMeta will fill this gap. Different types of web3 publishers can contact advertisers on our platform or bid for their own display platforms on the platform to obtain the most suitable advertising resources for their platforms. Please note that all of this is transparent, public, and traceable.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/16d3fdc2-4e86-4a68-982d-03f4ee31e15c/Untitled.png)

**User**

> Web3/Metaverse users who use AdMeta products to complete ad tasks and earn rewards from advertisers
> 

Users can encounter ad tasks placed by advertisers on the AdMeta platform or through publishers, and they can earn advertising revenue after completing the tasks. At the same time, they will also earn points. With the increase in points, the corresponding level of advertising categories will also increase, which can more accurately match ads they like and reduce the push of disliked ads. More benefits will also be unlocked for them. For users, they do not need to worry about any privacy issues caused by using ZK. All data related to advertising is completed on the local browser and will not be made public elsewhere, while on-chain data is transparent and traceable. In this way, users can surrender ownership of their data and profit from it without compromising any privacy.

While protecting user privacy, user identity data sources are crucial for **precise targeting**. AdMeta expands our user identity data sources through various means such as DID, SBT, and AdMeta native.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3736fc10-0f42-42ce-ba65-f168ecea314a/Untitled.png)

## Product Architecture

Admeta's products can be divided into three layers in total.Admeta combines on-chain and off-chain technologies and applications. Off-chain applications include web apps, browser extensions, SDKs, etc., while on-chain applications include dApps, cross-chain dApps, Admeta parachains, and more. As an ad platform that values user privacy protection, Admeta uses zkSNARK and IPFS technologies to protect user information and privacy.

**Application layer**

Products such as Webapp, Extension and SDK that interact with users, advertisers and publishers directly

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9f1e71f7-1c92-42b9-b8c1-da732dab078c/Untitled.png)

**Cross-chain middleware**

The AdMeta Blockchain implementation, with main functionalities of ad management, ad matching, bidding,governance etc.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/929ad32f-ad5a-4355-a2cf-256eda3a53fe/Untitled.png)

**Privacy and storage layer**

The decentralized storage layer for both private and public data. The privacy layer guarantees that only users themselves can access their data.
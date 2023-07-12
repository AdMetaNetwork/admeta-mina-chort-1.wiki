AdMeta WebApp and AdMeta Browser Extension were built to allow users to better interact with the AdMeta blockchain. It now supports AdMeta Testnet by default. here are a few steps to introduce the basic features.

### Install AdMeta Extension

1. Open the project folder `https://github.com/AdMetaNetwork/admeta-mina-chort-1/tree/main/extension` 

2. Run 
```shell
yarn 
yarn build
```

3. You will get a `dist` folder in the root directory, Open chrome install extension page `chrome://extensions/`, and Import the `dist` directory into the installation

![Untitled](https://github.com/AdMetaNetwork/mina-chort/raw/main/img/install.png)

### Agree the protocl and read the whitelists

In the world of AdMeta, we need to collect some of your privacy data only from whitelisted websites, and if you agree, we can serve you better and reward you with ads.

![Untitled](https://github.com/AdMetaNetwork/mina-chort/raw/main/img/agree.png)

### Web APP

1. Open the project folder `https://github.com/AdMetaNetwork/admeta-mina-chort-1/tree/main/dapp`

2. Run 
```shell
yarn 
yarn dev
```

3. Install Auro extension and Metamask extension.
    
    ![Untitled](https://github.com/AdMetaNetwork/mina-chort/raw/main/img/auro.png)
    
4. Connect your wallet.

![Untitled](https://github.com/AdMetaNetwork/mina-chort/raw/main/img/Wallet.png)

5. After successfully singed in, you will see a dashboard indicating a summary of your ad related [[data.You](http://data.you/)](http://data.You) will see many data in dashboard like current all level and current single level.
    
    ![Untitled](https://github.com/AdMetaNetwork/mina-chort/raw/main/img/webapp.png)
    
6. After you click the ’Data Sync’ Button,data sync service will be operated.Mina privacy data is processing now.
    
    ![Untitled](https://github.com/AdMetaNetwork/mina-chort/blob/main/img/click.png)
    
7. Wait a moment and Mina ZK proof will be completed.And the result is uploaded to EVM.
    
    ![Untitled](https://github.com/AdMetaNetwork/mina-chort/raw/main/img/zk.png)
    
8. When come back to our Web APP homepage,the data has been sent to EVM completedly.

![Untitled](https://github.com/AdMetaNetwork/mina-chort/raw/main/img/complete.png)

### Browser extension

Users can read the latest category and score information in the browser extension.The score of the corresponding category will also increase when you have performed the browsing operation of the whitelisted website.

![Untitled](https://github.com/AdMetaNetwork/mina-chort/raw/main/img/browser.png)

For example, when you browse decentraland's website for more than a certain amount of time, you will earn ten points in the gamefi field, and as your score rises, so will your rank according to the score rating model

![Untitled](https://github.com/AdMetaNetwork/mina-chort/raw/main/img/gamefi.png)

After you have browsed for a certain amount of time, you will need to manually sync the browser extension data to the dapp side, press 'Data Sync' to do this.

![Untitled](https://github.com/AdMetaNetwork/mina-chort/raw/main/img/browsersync.png)

Now we can see that your data has been synced to the dapp side！

![Untitled](https://github.com/AdMetaNetwork/mina-chort/raw/main/img/dappsync.png)

### AdMeta SDK

We will also match each user with an ad task in our SDK based on the different user tags.Users will also be rewarded for completing different advertising tasks.

![Untitled](https://github.com/AdMetaNetwork/mina-chort/raw/main/img/SDK1.png)

Here is a simple example where the user needs to connect to the wallet while browsing AdMeta's telegram group and withdraw the reward after completing the above tasks

![Untitled](https://github.com/AdMetaNetwork/mina-chort/raw/main/img/sdk2.png)

Now you can see your rewards in your wallet.

![Untitled](https://github.com/AdMetaNetwork/mina-chort/raw/main/img/sdk3.png)

### AdMeta EVM Contract

Open the project folder `https://github.com/AdMetaNetwork/admeta-mina-chort-1/tree/main/evm-contract`

Contract features include:
1. Ad publish
2. Ad Match
3. User data storage
4. Ad completes signature verification
5. Claim reward

If you want to test manually, You can open `remix` and directly compile and deploy the testnet


### AdMeta Mina Contract

Open the project folder `https://github.com/AdMetaNetwork/admeta-mina-chort-1/tree/main/mina-contract`

Contract features include:
1. Verification score
2. Verification level
3. Off-Chain Merkel Storage
4. Generate ZK proof

If you want to test manually, You can open mina tutorials deploy contract `https://docs.minaprotocol.com/zkapps/tutorials/deploying-to-a-network` and directly compile and deploy the testnet
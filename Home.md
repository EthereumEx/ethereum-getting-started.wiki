# Getting Started
Ethereum dApps have two key components:  the on-blockchain code that is used for high security guarantees on a public or private blockchain (server-like), and the local front ends that provide user interface and off-blockchain functionality to the user (client-like).

In this guide we provide basic instructions for getting started with dApp development by using the Geth blockchain client for interacting with the blockchain and MeteorJS to create an HTML5 front end that interacts with it via Javascript APIs. For further details on each component of this stack, or to explore some of the many other possibilities for developing dApps on Ethereum, feel free to consult the following links as a reference:

* [Frontier Guide](https://ethereum.gitbooks.io/frontier-guide/content/)
* [Ethereum Development Tutorial](https://github.com/ethereum/wiki/wiki/Ethereum-Development-Tutorial)
* [Solidity Tutorial](https://github.com/ethereum/wiki/wiki/Solidity-Tutorial)
* [Mix IDE](https://github.com/ethereum/wiki/wiki/Mix:-The-DApp-IDE)
* [Ethereum JavaScript API](https://github.com/ethereum/wiki/wiki/JavaScript-API) 
* [Building Ethereum (Go client)](https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum)
* [Ethereum Forums](https://forum.ethereum.org/)
* [List of dApps](http://dapps.ethercasts.com/); some are open-source. 
* [dApp Builder](https://github.com/SilentCicero/meteor-dapp-builder)

Let's begin by getting our stack set up.  Although developing dApps that use the public Ethereum blockchain is in some sense no different than using a private blockchain or a local test blockchain, a few practical factors make it easier to start with controlled environments.  This guide will show you how to set up your own local blockchain for testing so that you don't have to worry about things like obtaining ether to pay for blockchain space.  During the hackathon itself, we will also make available a shared private blockchain on a designated IP address so that different teams and machines can easily interoperate or take advantage of shared tools.



## Anatomy of an Ethereum Contract
In this case we'll look at a simple storage program. 

#### Solidity Code

```
contract SimpleStorage {
    uint storedData;
    function set(uint x) {
        storedData = x;
    }
    function get() constant returns (uint retVal) {
        return storedData;
    }
}
```

#### ABI
```
[
  {
    "constant": false,
    "inputs": [
      {
        "name": "x",
        "type": "uint256"
      }
    ],
    "name": "set",
    "outputs": [],
    "type": "function"
  },
  {
    "constant": true,
    "inputs": [],
    "name": "get",
    "outputs": [
      {
        "name": "retVal",
        "type": "uint256"
      }
    ],
    "type": "function"
  }
]
```


#### Byte Code
Here is the Ethereum Byte code for this contract: 
<code>6060604052603b8060116000396000f300606060405260e060020a600035046360fe47b1811460245780636d4ce63c14602e575b005b6004356000556022565b6000546060908152602090f3 </code>

#### Complete Javascript Code

```
var abi = [
        {
            "constant": false,
            "inputs": [
                {
                    "name": "x",
                    "type": "uint256"
                }
            ],
            "name": "set",
            "outputs": [],
            "type": "function"
        },
        {
            "constant": true,
            "inputs": [],
            "name": "get",
            "outputs": [
                {
                    "name": "retVal",
                    "type": "uint256"
                }
            ],
            "type": "function"
        }
    ],
    code = '6060604052603b8060116000396000f300606060405260e060020a600035046360fe47b1811460245780636d4ce63c14602e575b005b6004356000556022565b6000546060908152602090f3',
    deployTransactionObject = {
        from: web3.eth.accounts[0],
        gas: 300000,
        data: code,
    },
    setTransactionObject = {
        from: web3.eth.accounts[0],
        gas: 300000,
    };
```

#### Setup Contract in JS
Setup the SimpleStorage Contract Object in JS
```
var SimpleStorage = web3.eth.contract(abi);
```

#### Deploy
 Deploy a new SimpleStorage contract to the Ethereum blockchain
```
SimpleStorage.new(deployTransactionObject, function(err, contract){
    if(err)
        console.log('There was an error deploying your SimpleStorage contract on the Blockchain: ', err);

    if(!err) {
        if(!contract.address) {
            console.log('Your transaction was posted to the Ethereum blockchain with this hash identifier: ', contract.transactionHash);
        } else {
            console.log('Your contract was deployed to this address on the blockchain: ', contract.address);
        }
    }
});
```

#### Accessing Storage
Once you have deployed your SimpleStorage contract, use the address provided below as the .at address
to set up a SimpleStorage Contract Instance
```
var contractInstance = SimpleStorage.at('0x7de20ad122e172d75086abe4df51841851f2019c');
```

#### Set Stored Value
 Set Stored Value in your SimpleStorage contract on the Ethereum blockchain

```
contractInstance.set.sendTransaction(456, setTransactionObject, function(err, result){
    if(err)
        console.log('Error Saving Data on SimpleStorage: ', err);

    if(!err)
        console.log('Transaction Hash: ', result);
});
```


#### Retrieve Stored Value
Get the stored value from your SimpleStorage contract on the Ethereum blockchain
```
contractInstance.get.call(function(err, result){
    if(err)
        console.log('Error Calling Contract', err);
    
    if(!err)
        console.log('Stored Value: ', result);
});
```

For more MeteorJS-based decentralized applications please check out <https://github.com/SilentCicero?tab=repositories>. 

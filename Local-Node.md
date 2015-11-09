 

Each Ethereum client can be used easily as a single node private blockchain (run on localhost). This is very useful for testing or demonstrating decentralized applications and smart contracts. 

## Local Node on Private Blockchain
To set up a private blockchain (single machine) on your localhost you will need an Ethereum client installed; for this case we will use the Go-Ethereum client <i> geth</i> (installation instructions). From the command line or terminal prompt type:

### Step 1: Genesis Block

If you are building a private blockchain you will need to define a genesis block. A genesis block sets the initial parameters and token distribution your private blockchain. This is fully customizable, but for simplicty please download pre-generated custom genesis block: <http://ledgerlabs.io/files/customgenesis.json>. Save this to the same directory where you will run the main geth commands. 


### Step 2:  Deploy Private network
When you are ready to deploy your own custom blockchain, run the following command from the same directory as your custom genesis file (or specify the directory manually). 

(A) Create a new account; only needs to be done once: 

<code> geth --datadir="~/test/" account new</code>, and type in a new password. 

(B) Instatiate and run the new network; the genesis command <code>--genesis customgenesis.json</json> only needs to run once for your private network:

<code> geth --genesis customgenesis.json --datadir="~/test/" --networkid 23422 --rpc --rpccorsdomain="*" --rpcport="8545" --minerthreads="1" --mine --nodiscover --maxpeers=0 console </code>

There are a few things to note about the options here. 

* <code>--unlock 0 </code> This unlocks the first account on the system. Important if the contract you deploy on this node needs to send funds from its main account. 

* <code> --console</code> This enables the javascript console.

*<code>--rpcport="8545"</code> This is the default rpc port, and does not have to specified, but add/change this if you want to use a non-default port. 

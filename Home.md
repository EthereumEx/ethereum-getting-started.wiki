# Getting Started
Ethereum dApps have two key components:  the on-blockchain code that is used for high security guarantees on a public or private blockchain (server-like), and the local front ends that provide user interface and off-blockchain functionality to the user (client-like).

In this guide we provide basic instructions for getting started with dApp development by using the Geth blockchain client for interacting with the blockchain and MeteorJS to create an HTML5 front end that interacts with it via Javascript APIs. For further details on each component of this stack, or to explore some of the many other possibilities for developing dApps on Ethereum, feel free to consult the following links as a reference:

* [Frontier Guide](https://ethereum.gitbooks.io/frontier-guide/content/)
* [Ethereum Development Tutorial](https://github.com/ethereum/wiki/wiki/Ethereum-Development-Tutorial)
* [Ethereum JavaScript API](https://github.com/ethereum/wiki/wiki/JavaScript-API) 
* [Building Ethereum (Go client)](https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum)
* [Ethereum Forums](https://forum.ethereum.org/)
* [List of dApps](http://dapps.ethercasts.com/); some are open-source. 

Let's begin by getting our stack set up.  Although developing dApps that use the public Ethereum blockchain is in some sense no different than using a private blockchain or a local test blockchain, a few practical factors make it easier to start with controlled environments.  This guide will show you how to set up your own local blockchain for testing so that you don't have to worry about things like obtaining ether to pay for blockchain space.  During the hackathon itself, we will also make available a shared private blockchain on a designated IP address so that different teams and machines can easily interoperate or take advantage of shared tools.

## Preparing for a local test chain

The first block in a new chain is referred to as a "genesis block".  By default, Ethereum clients will use the public Ethereum blockchain and its corresponding genesis block.  In order to cleanly differentiate your private test network from the public(and prevent clients from trying to merge them), utilising a separate genesis block is considered best practice.  Fortunately, the steps for doing so are simple:

1.  Download the custom genesis block from [this link](http://tech.lab.carl.pro/_media/kb/ethereum/customgenesis.json)
2.  Select a random 5 digit number to act as your unique network id, i.e. using [random.org](https://www.random.org/)


## Installing the Geth Ethereum client

Next, it's time to install the actual client which will manage your private blockchain.  A variety of easy installation methods are available, depending on your OS:

To install on linux (Ubuntu) run the follow commands: 

    sudo apt-get install software-properties-common
    sudo add-apt-repository -y ppa:ethereum/ethereum
    sudo apt-get update
    sudo apt-get install ethereum

**Mac**: You will need the "<a href="http://brew.sh/">Homebrew</a>" packages.
  
    brew tap ethereum/ethereum
    brew install ethereum

**Windows**: You will need to install the [chocolatey.org](https://chocolatey.org/) system, and then install Geth from its package manager. From an administrative command prompt run:

    @powershell -NoProfile -ExecutionPolicy Bypass -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin

and then

    choco install geth-stable --version=1.2.2.0

By default choco installs geth in an obscure directory:  it can be found in C:\ProgramData\chocolatey\lib\geth-stable\tools if you want to run it or add it to your system path.
    
## Setting up a Geth account and Using the Console
To run Geth with your private test blockchain, we will pass it our genesis block with the --genesis parameter, and our unique network id with the --networkid parameter.  If you are interested in further customisation, such as using a different user or data directory so that you can interact with both your private test chain and the public network, refer to the documentation [here](http://tech.lab.carl.pro/kb/ethereum/testnet_setup).

Assuming you have Geth added to your system path and are in the same folder as your downloaded copy of the genesis block, you can now launch geth with a command like this, except replacing 12345 with your own random number:

    geth account new --genesis customgenesis.json --networkid 12345 -nodiscover

When it launches, there will be a disclaimer to agree to, and you will be asked to enter a password for your local ethereum account.  Once in, type "exit" and hit enter to leave Geth.

For the purposes of this guide, we now want to pass a few more options.  Run Geth again, this time using the following options (again replacing the networkid with your own of course):

    geth --genesis customgenesis.json --networkid 12345 --rpc --rpccorsdomain="*" --ipcapi "admin,eth,miner" --rpcapi "eth,web3" --mine --unlock=0 --verbosity=5 --maxpeers=0 --nodiscover --minerthreads="4" console

This time geth may take a while to start up, because we have passed options to begin mining on our test blockchain.  Geth will also prompt you for your password since we have asked it to unlock your account for RPC access.  For a full list of options that can be passed to Geth, feel free to refer [here](https://github.com/ethereum/go-ethereum/wiki/Command-Line-Options) or simply use the --help parameter.

Once it finishes getting ready to mine (about 5 to 10 minutes), Geth will now be creating its own local test blockchain, and serving access to a wide variety of functions over RPC.  Note that a configuration like this would be quite insecure for anything other than testing!!

If mining heats up your computer too much (by consuming 100% of your CPU, as it is designed to), you can stop geth after it has mined a few blocks (giving you test ether to use) and restart it without the --mine parameter.  Keep in mind that you may still need to mine more blocks later for testing or contract inclusion reasons.  Another common concern is being flooded with too many console messages, which can be dealt with by appending a log file, as in:

    geth console 2>> geth.log

  
## Deploying your first dApp
Now, it's time to get MeteorJS set up! If MeteorJS isn't already installed, do so now: 

**Linux & Mac**: To install meteor from your terminal, run <code>curl https://install.meteor.com/ | sh</code> from the terminal. 

**Windows**: Download the binary: <a href="https://install.meteor.com/windows">https://install.meteor.com/windows</a>

To start using a dApp we can grab one from github. Let's try the following example. From the terminal or command prompt:

    mkdir dapps
    cd dapps
    git clone https://github.com/SilentCicero/meteor-dapp-boilerplate.git
    cd meteor-dapp-boilerplate
    cd apps
    meteor

In a separate window make sure that you have your Geth rpc instance (described above) running in the background. From the browser now go to http://localhost:3000 to view this app in action. This is a simple app: it just shows the current ether balances of your local wallets. 
 
## Writing and Compiling your First Contract
To start writing your own on-blockchain "contract" code, you will need a compiler for the Ethereum virtual machine.  You could host your own, but using an online version is much easier.  For this guide we recommend using [Cosmo](http://cosmo.to/).  To compile your first smart contract, you can select one of the many examples from [this tutorial](https://github.com/ethereum/go-ethereum/wiki/Contract-Tutorial) or just use the default that Cosmo loads with.  You can ignore the instructions on the page about installing your own compiler unless you're interested in doing so.

That's it!  Once your example contract has been compiled, submit it to Geth from either the console or via the web3alsdfja;lsdfa;jsldfkajsl;dfkajs;lks;

## Private Blockchain or Local Cluster
A private network is an ethereum blockchain with trusted nodes, and is usually operated within a single organization that wants to ensure the data written to the blockchain is not accessible or viewable outside of the organization (such as a bank). For instructions on setting up a private blockchain see <https://github.com/ethereum/go-ethereum/wiki/Setting-up-private-network-or-local-cluster>. For a discussion on the nature of private and consortium blockchains, see <https://blog.ethereum.org/2015/08/07/on-public-and-private-blockchains/>, 

Note that for the hackathon, a single node (described above) is fine. 
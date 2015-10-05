This "Getting Started" guide is designed to help developers set up a local ethereum test network and start developing decentralized applications and smart contracts with minimal friction. Ethereum itself is a robust platform, with multiple full stack options, but for this walkthrough focus on using the Go client (geth) and MeteorJS stack. For a full guide to installing, using, and developing on the Ethereum platform please visit <https://ethereum.gitbooks.io/frontier-guide/content/>.

Technical note: A local node / private blockchain will be set up during the hackathon, and the intranet IP address for your <code>geth --rpc</code> connections for that private node will be made available during setup for the hackathon. Of course, you can also set up a node quite easily for your own pre-hackathon development and testing, and instructions for how to do that are provided below. Fortunately, given that development is being done in a testing environment off of the main-net, you do not need to purchase any ether to operate your code; the simple <code> --mine</code> flag will be sufficient to generate locally usable ether. 

# Getting Started

## Ethereum Installation
The ethereum commands and operations are the same across systems, but the mechanisms for installing Geth and other Ethereum clients differs across platforms. (<a href="https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum">Full instructions</a>). To install on linux (Ubuntu) run the follow commands: 

    sudo apt-get install software-properties-common
    sudo add-apt-repository -y ppa:ethereum/ethereum
    sudo apt-get update
    sudo apt-get install ethereum

**Mac**: You will need the "<a href="http://brew.sh/">Homebrew</a>" packages.
  
    brew tap ethereum/ethereum
    brew install ethereum

**Windows**: You will need to install the <a href="stable">chocolatey.org</a> system, and then install Geth from its package manager. From the PowerShell:

    PS\:> iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))

and then

    choco install geth-stable
    
## Setting up a Geth account
The first thing to do after installation is set up a local account. Run  <code> geth account new </code> from the terminal to create a new local account. If you already have a wallet, import it using <code>geth import wallet /path/to/wallet.json</code>. You can list the wallets/accounts on your system by running <code>geth account list</code>. A full set of <a href="https://github.com/ethereum/go-ethereum/wiki/Command-Line-Options">geth commands</a> by typing <code>geth --help</code>. 

## Console
Ethereum uses a javascript runtime environment (JSRE) that can be used in either interactive (console) or non-interactive (script) mode: <https://github.com/ethereum/go-ethereum/wiki/JavaScript-Console>. Accessing the console is a matter of running <code>geth console</code>, with various flags to suit particular purposes. The default console has a high level of verbosity, and will show information about blockchain synchronization and downloading operations. To move such output to a text file and out of the console display screen, use <code>geth console 2>> geth.log</code>
 

### Local Test Node
Ethereum makes it easy to set up your node or private blockchain:

     geth --rpc --rpcaddr="0.0.0.0" --rpccorsdomain="*" --mine --unlock=0 --verbosity=5 --maxpeers=0 --minerthreads="4" 

This will autogenerate a DAG file, which will take about 5 to 10 minutes to create; once generated it will be reused for future instances of geth on your system. Using this command you will have a local node that is serving http://localhost:3000, but you can change the address, or connect to another system on your network by changing the <code> --rpcaddr="x.x.x.x"</code> value. Note that after you've mined a few blocks you can stop the process <code> ctl+z </code> and restart without the <code> --mine </code> option.

For more information about geth, and relevant command line options, please see <https://github.com/ethereum/go-ethereum/wiki> 

#### Meteor Installation 
Linux & Mac: To install meteor from your terminal, run <code>curl https://install.meteor.com/ | sh</code> from the terminal. 

Windows: Download the binary: <a href="https://install.meteor.com/windows">https://install.meteor.com/windows</a>


## Deploying your first dApp
Let's start with a sample dApp
On this stack you can start by cloning a boilerplate dApp and running Meteor. For example: 

    mkdir dApps
    cd dApps
    git clone https://github.com/SilentCicero/meteor-dapp-boilerplate.git
    cd meteor-dapp-boilerplate
    cd apps
    meteor

If you have a geth rpc instance running in a different terminal window, just open a browser to http://localhost:3000 to view this app in action. 

## Writing and Compiling your First Contract
There are two main approaches here: host your own compiler, or use an online version. Ethereum has a nice walkthrough for writing your first contract, and instructions for compiling that using <code>solc</code> or an online solidity compiler. Please read: <https://github.com/ethereum/go-ethereum/wiki/Contract-Tutorial>. This page also includes several excellent examples of smart contracts: greeter, crypto coin, crowdfunder, and a decentralized democracy system.

For simplicity, when it comes to compiling your apps we recommend using an online compiler (run locally or remotely): Cosmo <http://cosmo.to/> or RealTime Solidity Compiler <https://chriseth.github.io/browser-solidity/>. 


## Private Blockchain or Local Cluster
A private network is an ethereum blockchain with trusted nodes, and is usually operated within a single organization that wants to ensure the data written to the blockchain is not accessible or viewable outside of the organization (such as a bank). For instructions on setting up a private blockchain see <https://github.com/ethereum/go-ethereum/wiki/Setting-up-private-network-or-local-cluster>. For a discussion on the nature of private and consortium blockchains, see <https://blog.ethereum.org/2015/08/07/on-public-and-private-blockchains/>, 

Note that for the hackathon, a single node (described above) is fine. 

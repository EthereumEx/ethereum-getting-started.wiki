## Setting up a Geth account and Using the Console
When you first install Geth you will need to create a new account (unless you've simply copied accounts in your keystore directory from another system). Using the terminal (Mac/Linux) or Command prompt (Windows), type: 

    geth account new

When it launches, there will be a disclaimer to agree to, and you will be asked to enter a password for your local ethereum account.  It will print an address and exit. You now have an ethereum address. Yay! But what just happened? Geth created an account file in something called the keystore directory. All accounts/wallets that you create will be placed in the keystore directory, regardless of which client you are using. For reference, it is stored within the main ethereum directory containing the other relevant files. It's a good idea to always make backups of your keystore directory:

    Mac: ~/Library/Ethereum
    Linux: ~/.ethereum
    Windows: %APPDATA%/Ethereum 

Now that we have a new account we want to put geth into action. For a full list of commands, type `geth --help` (or visit [here]((https://github.com/ethereum/go-ethereum/wiki/Command-Line-Options))). If you just want to run geth and connect to the main ethereum network, simply type `geth` or, if you want to enable geth with a javascript console, type `geth console`. At the current blockchain size that will start downloading a 9GB data chain. For developers though, we want to connect to a test net where we can easily get some ether and test our contracts. To that we will connect either to the test-net or to our own local node. 

Let us assume, however, that you have one computer for both development and daily operation. In this case you probably have the main 9GB chain downloaded, but you also want to do some test contracts before deploying to the main network. In this case, which I imagine is quite common, you will want to manage your test accounts and test blockchain separately from your main accounts. To do this we create a directory, say "testnet", and tell geth that that is where it should store its operations. 

    geth --datadir="~/testnet" account new

You have to make the testnet directory somewhere, and then point geth's datadir option to that directory. What this will do is create another ethereum directory for the keystore and chaindata files, and keep those separate from the default directory; you're essentially specifying a non-default directory.


    geth --genesis customgenesis.json --networkid 45245 --rpc --rpccorsdomain="*" --mine --unlock=0  --maxpeers=0 --nodiscover --minerthreads="2" console`

k your account for RPC access.  For a full list of options that can be passed to Geth, feel free to refer [here] or simply use the --help parameter.

After you enter your password and it finishes getting ready to mine (about 5 to 10 minutes), Geth will now be creating its own local test blockchain, and serving access to a wide variety of functions over RPC.  Note that a configuration like this would be quite insecure for anything other than testing!!  When yFo ou need to exit Geth you can just type "exit" into the Geth console and it will cleanly shut down.

If mining heats up your computer too much (by consuming 100% of your CPU, as it is designed to), you can stop geth after it has mined a few blocks (giving you test ether to use) and restart it without the --mine parameter.  Keep in mind that if you do this you may still need to mine more blocks later for testing or contract inclusion reasons.  Another common concern is being flooded with too many console messages, which can be dealt with by appending a log file, as in:

    geth console 2>> geth.log

We have included more in-depth instructions for deploying your own private blockchain in [Local Node](https://github.com/ledgerlabs/ethereum-getting-started/wiki/local-node) section of this wiki. The contract code that you write and deploy on your private testnet can also be deployed on the main ethereum network if you have purchased or acquired ether; in the meantime, testnet and private ether is free. 
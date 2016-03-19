### March 18th, 2016 Session
In this session we built a basic Auction in solidity and called it using a simple javascript/html interface. Both the Solidity and HTML/Javascript code is below. Note: we fixed up the Auction contract and dApp from last night. I can't believe how complicated it was originally. It’s so clear to me now. Well, we tried. What a journey. Here is a working Auction dApp.  

### Solidity Code
```
contract Auction {
    uint public endTime;
    uint public highestBid;
    address public winner;
    
    event Bid(address _sender, uint _highestBid);

    function Auction () {
       endTime = now + 7 days;
    }
    
    function bid () {
        if(msg.value <= highestBid
            || endTime < now)
            throw;
            
        highestBid = msg.value;
        winner = msg.sender;
        Bid(msg.sender, msg.value);
    }
}
```
That's it for the Solidity code part of the auction. Amazingly simple. 

### HTML dApp code (with Javascript):
```
<html>
	<head>
		<script src="web3.js"></script>
	</head>

	<body>
		<h2>Auction dApp</h2>
		<hr />
		<button id="deploy" onClick="deploy();">Deploy Auction Contract</button>
		<hr />
		<input type="number" id="bidAmount" placeholder="Bid Amount (e.g. 1 ether)" />
		<button id="bid" onClick="bid();">Bid</button>
		<button id="lookup" onClick="lookup();">Get Info (Highest Bid, Winner...)</button>
		<hr />
		<div id="results"></div>

		<script type="text/javascript">
        			window.web3 = new Web3();
        			web3.setProvider(new web3.providers.HttpProvider('http://104.236.65.136:8545/'));

			var auctionContract = web3.eth.contract([{"constant":false,"inputs":[],"name":"bid","outputs":[{"name":"highestBid","type":"uint256"}],"type":"function"},{"constant":true,"inputs":[],"name":"endTime","outputs":[{"name":"","type":"uint256"}],"type":"function"},{"constant":true,"inputs":[],"name":"highestBid","outputs":[{"name":"","type":"uint256"}],"type":"function"},{"constant":true,"inputs":[],"name":"winner","outputs":[{"name":"","type":"address"}],"type":"function"},{"inputs":[],"type":"constructor"},{"anonymous":false,"inputs":[{"indexed":false,"name":"_sender","type":"address"},{"indexed":false,"name":"_highestBid","type":"uint256"}],"name":"Bid","type":"event"}]);

			var auctionInstance = auctionContract.at("0x3bb91297487579481c969991a5a9eabad289bd37");

			function deploy() {
				var transactionObject = {
					 from: web3.eth.accounts[0], 
					 data: '60606040525b62093a8042016000600050819055505b6101cf806100236000396000f360606040526000357c0100000000000000000000000000000000000000000000000000000000900480631998aeef1461005a5780633197cbb614610069578063d57bde791461008c578063dfbf53ae146100af57610058565b005b6100676004805050610120565b005b61007660048050506100e8565b6040518082815260200191505060405180910390f35b61009960048050506100f1565b6040518082815260200191505060405180910390f35b6100bc60048050506100fa565b604051808273ffffffffffffffffffffffffffffffffffffffff16815260200191505060405180910390f35b60006000505481565b60016000505481565b600260009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1681565b60016000505434111580610138575042600060005054105b1561014257610002565b3460016000508190555033600260006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908302179055507fe684a55f31b79eca403df938249029212a5925ec6be8012e099b45bc1019e5d23334604051808373ffffffffffffffffffffffffffffffffffffffff1681526020018281526020019250505060405180910390a15b56', 
					 gas: 3000000
				   };

				var auction = auctionContract.new(transactionObject, function(err, contract){
					if (err)
						document.getElementById("results").innerHTML = 'Error while deploying auction contract, the error was: ' + err;

					if (typeof contract.address != 'undefined') {
						document.getElementById("results").innerHTML = 'Auction contract mined! <br /><br /> Contract Address: <br />' + contract.address + ' <br /><br /> Transaction Hash: <br />' + contract.transactionHash;

						// set the current auction instance to the newly deployed auction contract (make things easier)
						auctionInstance = contract;
					}else{
						document.getElementById("results").innerHTML = 'Auction contract mining... <br /><br /> Transaction Hash: <br />' + contract.transactionHash;
					}
				 });
			};
			
			function bid() {
				var value = web3.toWei(document.getElementById("bidAmount").value, 'ether');
				var transactionObject = {
					 from: web3.eth.accounts[0],
					 value: value,
					 gas: 3000000
				   };

				auctionInstance.bid(transactionObject, function(err, result){
					if(!err)
						document.getElementById("results").innerHTML = 'Bid processing... <br /><br /> Bid Amount: <br /> ' + value + ' wei <br  /><br /> Transaction Hash: <br />' + result;
					else
						document.getElementById("results").innerHTML = 'Bid error: ' + err;
				});

				auctionInstance.Bid({_sender: web3.eth.accounts[0]}, function(err, result){
					if(!err)
						document.getElementById("results").innerHTML = 'Bid success! <br /><br /> Transaction Hash: ' + result.transactionHash;
					else
						document.getElementById("results").innerHTML = 'Bid error: ' + err;
				});
			};

			function lookup() {
				auctionInstance.highestBid(function(err, highestBid){
					console.log(highestBid);

					document.getElementById("results").innerHTML = 'Highest bid: <br /> ' + web3.fromWei(highestBid, 'ether') + ' ether <br /> <br />';

					auctionInstance.winner(function(err, winnerAddress){
						document.getElementById("results").innerHTML += 'Winner: <br /> ' + winnerAddress;
					});
				});
			};
		</script>
</body>
</html>
```

### Key Concepts
* uint (unsigned integers)
* events
* `public` variable declarations
* `address` -- 20 byte storage
* msg.value, msg.sender etc; [global variables](http://solidity.readthedocs.org/en/latest/miscellaneous.html?highlight=global%20variables#cheatsheet) cheatsheet.
* underscore convention: use _name for input methods, without _ for outputs.
* [Time units](http://solidity.readthedocs.org/en/latest/units-and-global-variables.html?highlight=time#time-units): call now, day, week, minute, etc directly.
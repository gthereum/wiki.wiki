Since it's still early days for Gthereum, you can likely mine thousands of GTH in a few overnight sessions from your laptop. So far, this is the easiest way to get started. We are exploring other options, such as running on AWS, but we want to keep costs low for people just getting started.

Below are instructions for Mac, but if you're interested in other platforms, you can follow the [Ethereum documentation](https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum).

# Installing Ethereum (15 min.)
* Open Terminal
* Run:

`brew tap ethereum/ethereum`

* Run:

`brew install ethereum`

# Installing Gthereum (1 min.)

* You should be in your home folder for all these commands. To check, run: pwd and it should say something like:

`/Users/yourfirstname`

* Create a Gthereum folder. These are all case-sensitive:

`mkdir Gthereum`

* Open the Gthereum folder. To do this, type:

`open Gthereum`

* Place [genesis.json](https://raw.githubusercontent.com/gthereum/wiki/master/assets/jsons/genesis.json) there

* Back in Terminal run:

`geth --datadir ./Gthereum init ./Gthereum/genesis.json`

* This should create a geth folder within Gthereum. Go back to Finder and navigate to the geth folder

* Place the [static-nodes.json](https://raw.githubusercontent.com/gthereum/wiki/master/assets/jsons/static-nodes.json) in the geth folder

* In Terminal run:

`geth --datadir --fast ./Gthereum/ --networkid 775 --port 30301 console 2>> ./Gthereum/Gthereum.log`

* You should be in the geth console.

* After a few seconds, type:

`admin.peers`

* Your screen should look like this:

![structured text including caps, id, name, network, protocols, etc.](https://raw.githubusercontent.com/gthereum/wiki/master/assets/screenshots/admin.peers.png)

# Mining Gthereum (20 min.)

* From the geth console, run:

`personal.newAccount("<YOUR_PASSPHRASE>")`

* Write down your passphrase on a piece of paper and put it in a firesafe

* Run:

`miner.start()`

* Nothing will happen, and that's normal.

* Press cmd-T to create a new tab

* Run:

`tail -f Gthereum/Gthereum.log`

* You should see something like "Generating DAG: 3%"

* It took 7 min. per epoch on a 2016 Macbook Air.

* Eventually the DAG should finish and you should start to see something like this:

![Pickaxe emoji](https://raw.githubusercontent.com/gthereum/wiki/master/assets/screenshots/mined-block.png)

* You can then minimize this and let it run all night.

* To stop, in the first tab, type:

`miner.stop()`

* You can then switch to the second tab in Terminal, and see that mining has stopped.

* To check your balance, type:

`web3.fromWei(eth.getBalance(eth.coinbase))`

# Helpful Commands

We recommend you read and bookmark the [[Helpful Commands for Mac]] page.
# Terminal

geth --datadir ./Gthereum init ./Gthereum/genesis.json  
geth --fast --datadir ./Gthereum/ --networkid 775 --port 30301 console 2>> ./Gthereum/Gthereum.log

tail -f Gthereum/Gthereum.log

sudo apt-get upgrade ethereum

screen  
screen -r  
screen -ls

# Eth Console

eth.getBlock("latest")  
eth.blockNumber  

admin.nodeInfo.enode  
admin.peers  

personal.newAccount("<YOUR_PASSPHRASE>")  

miner.setEtherbase(eth.accounts[0])  
miner.setEtherbase("0x...")  
miner.start()

web3.fromWei(eth.getBalance(eth.coinbase))  
web3.fromWei(eth.getBalance(eth.accounts[0]))  
web3.fromWei(eth.getBalance("0x..."))  

# Screen

Ctrl+A, "  
Ctrl+A, c  
Ctrl+A, ESC  
Ctrl+A, d
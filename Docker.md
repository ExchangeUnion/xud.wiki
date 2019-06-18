This article explains how to use [`xud-docker`](https://github.com/ExchangeUnion/xud-docker), a 0-install containerized [xud](https://github.com/ExchangeUnion/xud) environment for

* **regtest**: producing blocks locally, mainly for development | Status: in development
* **simnet**: private chains maintained by exchange union cloud instances, automatic channel management and allocation of coins, trading against bots | Status: `in development` | Setup time: `~15 mins` | Recommended disk size: `>=5 GB`
* **testnet**: bitcoin testnet 3, litecoind testnet 4, ropsten | Status: `in development` | Setup time: `~2-10h` | Recommended disk size: `>=120 GB`
* **mainnet**: put your #reckless hat on | Status: `in development` | Setup time: `~1-3 days` | Recommended disk size: `>=500 GB`

### Requirements

1. Linux, macOS or [Windows with WSL 2](https://devblogs.microsoft.com/commandline/wsl-2-is-now-available-in-windows-insiders/).

2. docker >= 18.09
```
$ docker --version
Docker version 18.09.6, build 481bc77
```
3. docker-compose >= 1.24
```
$ docker-compose --version
docker-compose version 1.24.0, build 0aa59064
```
4. current user can run docker without sudo
```
$ docker run hello-world
```
If this doesn't work, [check here](https://docs.docker.com/install/linux/linux-postinstall/). If you don't have docker installed yet, follow [the official install instructions.](https://docs.docker.com/install/)



### How to run

Start the environment with
```bash
curl https://raw.githubusercontent.com/ExchangeUnion/xud-docker/master/xud.sh -o ~/xud.sh
bash ~/xud.sh
 
```
This guides you through a setup on first run, pulls necessary containers, syncs chains and gets you into `xud ctl` when all is up and ready. `xud ctl` takes [`xucli` commands](https://api.exchangeunion.com) and some more, like `status` to check on the underlying clients like `bitcoind`, `litecoind` or `geth`. Once the `xud` environment is setup and ready, `xud ctl` is 

Permanently set xud alias to launch `xud ctl` from anywhere:

Add the line `alias xud="bash ~/xud.sh"` to the end of `~/.bashrc`, then run `source ~/.bashrc`.

To inspect logs
```bash
#Simnet
docker-compose logs -f btcd/ltcd/geth/lndbtc/lndltc/raiden/xud
#Testnet
docker-compose logs -f bitcoind/litecoind/geth/lndbtc/lndltc/raiden/xud
```

Blockchain & wallet data is stored in
```bash
#Simnet
~/.xud-docker/simnet/data
#Testnet
~/.xud-docker/testnet/data
```

Shutdown environment, remove containers & all data
```bash
docker-compose down
# caution: this step removes all `xud` blockchain and wallet data from your system
rm -rf ~/.xud-docker/
rm -rf ~/xud.sh
```

### References
Simnet only:
* [btcd config options](https://godoc.org/github.com/btcsuite/btcd)
* [ltcd config options](https://godoc.org/github.com/ltcsuite/ltcd)

All others:
* [bitcoind config options](https://github.com/bitcoin/bitcoin/blob/master/share/examples/bitcoin.conf)
* [litecoind config options](https://litecoin.info/index.php/Litecoin.conf#litecoin.conf_Configuration_File)
* [geth config options](https://github.com/ethereum/go-ethereum/blob/master/README.md)
* [lnd config options](https://github.com/lightningnetwork/lnd/blob/master/sample-lnd.conf)
* [raiden config options](https://raiden-network.readthedocs.io/en/stable/config_file.html)
* [xud config options](https://github.com/ExchangeUnion/xud/blob/master/sample-xud.conf)

### Help us to improve!

`xud` is in alpha stage, as well as this wiki. Please help us to improve by opening issues (or even better PRs) for [xud](https://github.com/ExchangeUnion/xud/issues), [xud-docker](https://github.com/ExchangeUnion/xud-docker/issues), [xud-simnet](https://github.com/ExchangeUnion/xud-simnet/issues) and this [wiki](https://github.com/ExchangeUnion/xud-wiki/issues).

Feel like talking? Chat with us on [Discord](https://discord.gg/YgDhMSn)!

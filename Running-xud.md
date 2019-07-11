`xud` can be launched via `npm start` or the `xud` executable in the `bin` folder. If `xud` is installed globally, it can be launched from any directory.

Use `xud --help` to get up-to-date, optional command line arguments to override defaults and settings in the [configuration file ](https://github.com/ExchangeUnion/xud/wiki/Configuration) for a specific `xud` instance.

```
$ xud --help
Options:
  --help                         Show help                             [boolean]
  --version                      Show version number                   [boolean]
  --dbpath, -d                   The file path for the database         [string]
  --initdb                       Whether to initialize the db with data[boolean]
  --loglevel, -l                 Verbosity of the logger                [string]
  --logpath                      Path to the log file                   [string]
  --logdateformat                Format of the logger date              [string]
  --mainnet                      Whether to run XUD on mainnet         [boolean]
  --testnet                      Whether to run XUD on testnet         [boolean]
  --simnet                       Whether to run XUD on simnet          [boolean]
  --regnet                       Whether to run XUD on regnet          [boolean]
  --noencrypt                    Whether to disable nodekey encryption [boolean]
  --nomatching                   Whether to disable matching within xud[boolean]
  --nosanityswaps                Whether to disable sanity swaps       [boolean]
  --nobalancechecks              Whether to disable balance checks     [boolean]
  --xudir, -x                    Data directory for xud                 [string]
  --http.port                    Port to listen for http requests       [number]
  --lnd.[currency].certpath      Path to the SSL certificate for lnd    [string]
  --lnd.[currency].cltvdelta     CLTV delta for the final timelock      [number]
  --lnd.[currency].disable       Disable lnd integration               [boolean]
  --lnd.[currency].host          Host of the lnd gRPC interface         [string]
  --lnd.[currency].macaroonpath  Path of the admin macaroon for lnd     [string]
  --lnd.[currency].nomacaroons   Whether to disable macaroons for lnd  [boolean]
  --lnd.[currency].port          Port for the lnd gRPC interface        [number]
  --p2p.addresses                String array of reachable addresses     [array]
  --p2p.listen                   Listen for incoming peers             [boolean]
  --p2p.discover                 Automatically find & connect new nodes[boolean]
  --p2p.discoverminutes          Interval minutes for discover option   [number]
  --p2p.detectexternalip         Detect & advertise external ip address[boolean]
  --p2p.port, -p                 Port to listen for incoming peers      [number]
  --raiden.disable               Disable raiden integration            [boolean]
  --raiden.port                  Port for raiden REST service           [number]
  --rpc.host                     gRPC service host                      [string]
  --rpc.port, -r                 gRPC service port                      [number]
  --webproxy.disable             Disable web proxy server              [boolean]
  --webproxy.port, -w            Port for web proxy server              [number]
```
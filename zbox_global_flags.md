### Global Flags
Global Flags are parameters in zboxcli that can be used with any zbox command to override the default configuration. zbox supports the following global parameters.

| Flags                      | Description                                                  | Usage                                             |
| -------------------------- | ------------------------------------------------------------ | ------------------------------------------------- |
| --config string            | Specify a zbox configuration file (default is [$HOME/.zcn/config.yaml](#zcnconfigyaml)) | zbox [command] --config config1.yaml              |
| --configDir string         | Specify a zbox configuration directory (default is $HOME/.zcn) | zbox [command] --configDir /$HOME/.zcn2           |
| -h, --help                 | Gives more information about a particular command.           | zbox [command] --help                             |
| --network string           | Specify a network file to overwrite the network details(default is [$HOME/.zcn/network.yaml](#zcnnetworkyaml)) | zbox [command] --network network1.yaml            |
| --verbose                  | Provides additional details as to what the particular command is doing. | zbox [command] --verbose                          |
| --wallet string            | Specify a wallet file or 2nd wallet (default is $HOME/.zcn/wallet.json) | zbox [command] --wallet wallet2.json              |
| --wallet_client_id string  | Specify a wallet client id (By default client_id specified in $HOME/.zcn/wallet.json is used) | zbox [command] --wallet_client_id <client_id>     |
| --wallet_client_key string | Specify a wallet client_key (By default client_key specified in $HOME/.zcn/wallet.json is used) | zbox [command] --wallet_client_key  < client_key> |

 
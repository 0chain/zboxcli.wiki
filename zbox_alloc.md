## Creating a Storage Allocation

Zbox CLI provides a long list of components to use. Let's begin with the allocation of storage space on the 0Chain decentralized network.

For creating a storage allocation using Zbox. You need to have a wallet with tokens available for performing allocations.

### Register a Wallet

To register a wallet that can be used with the 0chain blockchain and blobbers.  Use the following Zbox command

```
 ./zbox register
```

‌Successful Response:

![img](https://gblobscdn.gitbook.com/assets%2F-MWVCk1eOhyqygYbBmaW%2F-MYCrGdbYNOJFTqpV4Uo%2F-MYCvgWhMykRIWyUgOcp%2Fzbox%20register%20wallet.JPG?alt=media&token=ca1fdbdb-bfad-4f4f-b5ea-2fc5fc9cfa49)

By default, the wallet information will be stored in `wallet.json` located in the .zcn folder of the linux home directory.

### Get Test Tokens

1. Get the test tokens into your wallet using the zwallet CLI tool. If you have not installed zwallet CLI clone the repository and install using these commands

```
git clone https://github.com/0chain/zwalletcli.git
cd zwalletcli
make install
```

After a successful build, running the `./zwallet`command should output a help section.

2. Now get the test tokens into your wallet by using the command

```
 ./zwallet faucet --methodName pour --input "{Pay day}"
```

On Successful response:

```
Execute faucet smart contract success with txn :  50e6cf293567e456527a13a6981f1188fb6eb6b930c805c7ddba5e7e26ba9e6f
```

3. Check Token balance using the command

```
./zwallet getbalance
```

Response:

```
Balance: 1 (1.46 USD)
```
## Create Allocation

1. Once the wallet has an available balance, you can create a storage allocation by using the Zbox `newallocation`command. To understand the syntax type run the command below

```
./zbox newallocation --help
```

This will output the mandatory and optional flags that can be used with the `newallocation` command.

```
Creates a new allocation

Usage:
  zbox newallocation [flags]

Flags:
      --allocationFileName string   --allocationFileName allocation.txt (default "allocation.txt")
      --cost                        pass this option to only get the min lock demand
      --data int                    --data 2 (default 2)
      --expire duration             duration to allocation expiration (default 720h0m0s)
  -h, --help                        help for newallocation
      --lock float                  lock write pool with given number of tokens, required
      --mcct duration               max challenge completion time, optional, default 1h (default 1h0m0s)
      --parity int                  --parity 2 (default 2)
      --read_price string           select blobbers by provided read price range, use form 0.5-1.5, default is [0; inf)
      --size int                    --size 10000 (default 2147483648)
      --usd                         pass this option to give token value in USD
      --write_price string          select blobbers by provided write price range, use form 1.5-2.5, default is [0; inf)

Global Flags:
      --config string              config file (default is config.yaml)
      --configDir string           configuration directory (default is $HOME/.zcn)
      --network string             network file to overwrite the network details (if required, default is network.yaml)
      --silent                     Do not show interactive sdk logs (shown by default)
      --wallet string              wallet file (default is wallet.json)
      --wallet_client_id string    wallet client_id
      --wallet_client_key string   wallet client_key

```

By default, `lock --float` specifier uses a float variable and is required to execute the new allocation command. All other specifiers such as `allocationFileName`  ,`data int`,`expire duration`,`parity`had default values if not specified.

```
data int: Data Sharders have a default value of 2.
Increasing them will provide high download/upload speeds. 
```

```
expire duration: Age of Allocation
```

```
parity: Parity Sharders have a default value of 2.Increasing them will provide high availability
```

```
size: Size of Allocation in bytes Default is 2147483648 (2 GB)`
```
```
mcct duration: For SLA purposes, choose accordingly, default is 1hr 
```

2. For getting started we can create a basic allocation with default types. This will only require essential specifiers such as `lock float`. We will add a float value of `0.5 `which will lock 0.5 tokens with the allocation. The complete command for the allocation can be executed by running

```
./zbox newallocation --lock 0.5
```

Successful Response will create an allocation with allocation ID:

![img](https://gblobscdn.gitbook.com/assets%2F-MWVCk1eOhyqygYbBmaW%2F-MYCrGdbYNOJFTqpV4Uo%2F-MYD-1m-wH_nEDFOYInR%2Fzbox%20new%20allocationdefault.JPG?alt=media&token=b5d9e3d8-3803-49c1-b757-bb9d3a83c88b)

Here allocation ID is `fd642333e6fbe484108485e1d71c3f8ad781b049fe5eb98dd8bf1a09cc23aba8`

If you are not able to create allocation and getting errors, check error causes in [Help and Troubleshooting Section](Community).

## List Allocation

1. Verify the created allocation using the command

```
./zbox listallocations
```

You will see your allocation ID listed with the default specifier configuration.

```
                                 ID                                |    SIZE    |          EXPIRATION           | DATASHARDS | PARITYSHARDS | FINALIZED | CANCELED |   R  PRICE   |   W  PRICE
+------------------------------------------------------------------+------------+-------------------------------+------------+--------------+-----------+----------+--------------+--------------+
 fd642333e6fbe484108485e1d71c3f8ad781b049fe5eb98dd8bf1a09cc23aba8 | 2147593648 | 2021-06-07 17:47:
```

‌









‌







‌

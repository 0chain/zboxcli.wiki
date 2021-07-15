## Advance Allocation

Creating an advance allocation requires the execution of `./zbox newallocation` command with customized parameters such as data, parity shards, preferred blobbers, and update allocation for size or expiry.

If you are creating your first allocation we recommend you read the [Create a Simple Storage Allocation](zbox_alloc) page before proceeding further . It contains all the prerequisite steps for creating your first allocation.

Parameters can be seen by typing `./zbox newallocation --help`

```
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
```

Let's create an allocation with 3 parity and data shards for better availability and upload/and download speeds. Specify allocation expiration to 200hrs, change allocation size from default 2GB(2147483648) to near 1GB (1000000000), and lock tokens.

Command :

```
./zbox newallocation --data 3 --lock 0.2 --parity 3 --expire 200h --size 100000000
```

Response:

```
Allocation created: 637191e4cc5d78c5e8f3943b96a7de6509ec7cba28fd593d302a86b4c062a6ef

```

Verify the advance allocation by using `./zbox listallocations` command

In the output you should see your advance allocation listed :

```
                                 ID                                |    SIZE    |          EXPIRATION           | DATASHARDS | PARITYSHARDS | FINALIZED | CANCELED | R  PRICE | W  PRICE
+------------------------------------------------------------------+------------+-------------------------------+------------+--------------+-----------+----------+----------+----------+

637191e4cc5d78c5e8f3943b96a7de6509ec7cba28fd593d302a86b4c062a6ef |  100000000 | 2021-04-23 04:11:44 +0000 UTC |          3 |            3 | false     | false    |     0.06 |     0.06

```


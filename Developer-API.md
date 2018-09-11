* [wallet_open](Developer-API#wallet_open)
* [wallet_close](Developer-API#wallet_close)
* [wallet_create](Developer-API#wallet_create)
* [wallet_unlock](Developer-API#wallet_unlock)
* [wallet_get_info](Developer-API#wallet_get_info)
* [wallet_account_create](Developer-API#wallet_account_create)
* [wallet_account_balance](Developer-API#wallet_account_balance)
* [wallet_account_transaction_history](Developer-API#wallet_account_transaction_history)
* [wallet_transfer_to_address](Developer-API#wallet_transfer_to_address)
* [wallet_get_account_public_address](Developer-API#wallet_get_account_public_address)
* [wallet_get_transaction](Developer-API#wallet_get_transaction)
* [blockchain_get_block_transactions](Developer-API#blockchain_get_block_transactions)
* [blockchain_get_block_count](Developer-API#blockchain_get_block_count)
* [blockchain_get_balance](Developer-API#blockchain_get_balance)



# wallet_open
|  Client  |   Method invocation                                                         |
|--------  |   -------                                                                   |
| Console  |   wallet_open wallet_name                                                   |
| RPC      |   {"jsonrpc":"2.0","id":2,"method":"wallet_open","params":["wallet_name"]}  |
# Example
    >>> wallet_open testsy
    OK

# wallet_close
|  Client  |   Method invocation                                                         |
|--------  |   -------                                                                   |
| Console  |   wallet_close                                                              |
| RPC      |   {"jsonrpc":"2.0","id":6,"method":"wallet_close","params":[]}              |
# Example
    >>> wallet_close
    OK

# wallet_create
|  Client  |   Method invocation                                                                             |
|--------  |   -------                                                                                       |
| Console  |   wallet_create wallet_name password                                                            |
| RPC      |   {"jsonrpc":"2.0","id":3,"method":"wallet_create","params":["wallet_name","password",""]}      |
# Example
    >>> wallet_create  walletname 12345678
    OK

# wallet_unlock
|  Client  |   Method invocation                                                                             |
|--------  |   -------                                                                                       |
| Console  |   wallet_unlock timeout password                                                                |
| RPC      |   "jsonrpc":"2.0","id":17,"method":"wallet_unlock","params":["timeout","password"]}             |
# Example
    >>> wallet_unlock  10 12345678
    OK

# wallet_get_info
|  Client  |   Method invocation                                                          |
|--------  |   -------                                                                    |
| Console  |   wallet_get_info                                                            |
| RPC      |   {"jsonrpc":"2.0","id":1,"method":"wallet_get_info","params":[]}            |
# Example
    >>> wallet_get_info
    {
      "data_dir": "C:/Users/Administrator/AppData/Roaming/Ti-Value-Test/wallets",
      "num_scanning_threads": 12,
      "open": true,
      "name": "walletname1",
      "automatic_backups": true,
      "transaction_scanning_enabled": false,
      "last_scanned_block_num": 2419,
      "last_scanned_block_timestamp": "2018-09-11T02:49:50",
      "transaction_fee": "0.01000 TV",
      "transaction_expiration_secs": 3600,
      "unlocked": true,
      "unlocked_until": "7 minutes ago",
      "unlocked_until_timestamp": "2018-09-11T03:02:45",
      "scan_progress": "100.00 %",
      "version": 109
    }

# wallet_account_create
|  Client  |   Method invocation                                                                             |
|--------  |   -------                                                                                       |
| Console  |   wallet_account_create  account_name                                                           |
| RPC      |   {"jsonrpc":"2.0","id":22,"method":"wallet_account_create","params":[account_name]}            |
# Example
    >>> wallet_account_create accountname
    TVGvHiQMF7rzEdeDCamuABdvaTqhJcvuLVD

# wallet_account_balance
|  Client  |   Method invocation                                                                             |
|--------  |   -------                                                                                       |
| Console  |   wallet_account_balance  account                                                               |
| RPC      |   {"jsonrpc":"2.0","id":49,"method":"wallet_account_balance","params":[account]}                |
# Example
    >>> wallet_account_balance zhj
    ACCOUNT                                                           BALANCE
    ============================================================
    zhj                                                               973.40728 TV

# wallet_account_transaction_history
|  Client  |   Method invocation                                                                             |
|--------  |   -------                                                                                       |
| Console  |   wallet_account_transaction_history account_name asset_symbol limit start_block_num end_block_num |
| RPC      |   {"jsonrpc":"2.0","id":11,"method":"wallet_account_transaction_history","params":["account_name","asset_symbol","limit","start_block_num","end_block_num"]}                   |
# Example
    >>> wallet_account_transaction_history zhj TV 2
    TIMESTAMP|           FROM|                                                                    TO|                                                                      
    AMOUNT|                  FEE|                 MEMO
    2018-09-11T08:52:19  |total                                                                    |zhj                                                                      
    |10.00000 TV              |0.00000 TV           |To: TVMmt18T...
    2018-09-11T08:52:58  |total                                                                    |zhj                                                                      
    |10.00000 TV              |0.00000 TV           |To: TVMmt18T...

# wallet_transfer_to_address
|  Client  |   Method invocation                                                                             |
|--------  |   -------                                                                                       |
| Console  |   wallet_transfer_to_address amount_to_transfer asset_symbol from_account_name to_address  memo_message strategy|
| RPC      |   {"jsonrpc":2.0,"id":1,"method":"wallet_transfer_to_address","params":["amount_to_transfer", "asset_symbol", "from_account_name","to_address","memo_message"，"strategy"]}            |
# Example
    >>> wallet_transfer_to_address 10 TV total TVMmt18TszmdjTvoj2zWddjeb61U1VR2ZnE
    {
      "index": 0,
      "entry_id": "f4576192ec2e04fe7674babc95ce8ba93d6ad967",
      "block_num": 0,
      "is_virtual": false,
      "is_confirmed": false,
      "is_market": false,
      "trx": {
      "expiration": "2018-09-11T09:52:58",
      "sub_account": "",
      "sub_inport_asset": {
      "amount": 0,
      "asset_id": 0
    },
    "operations": [{
        "type": "withdraw_op_type",
        "data": {
          "balance_id": "TV4FK62R56hvjEzpHbz9NHLykufiyfMSRjJ",
          "amount": 1010000,
          "claim_input_data": ""
        }
      },{
        "type": "deposit_op_type",
        "data": {
          "amount": 1000000,
          "condition": {
            "asset_id": 0,
            "slate_id": 0,
            "type": "withdraw_signature_type",
            "balance_type": "withdraw_common_type",
            "data": {
              "owner": "TVMmt18TszmdjTvoj2zWddjeb61U1VR2ZnE"
            }
          }
        }
      }
    ],
    "result_trx_type": "origin_transaction",
    "result_trx_id": "0000000000000000000000000000000000000000",
    "signatures": [
    "1f4a2cd290b05d73f0abb305b5816350255db8a93e54b0d559de57744ccc7937d03dd4c0266555e75ae
     71c998bbbfb98c6e9a00b098765c56356ccbefe460d8b61"
     ]
    },
     "ledger_entries": [{
        "from_account": "TV8Zuhyk3BsAgekQcmvaCdwprsPFnjF8kNwVZuZytqhTz68QUzoc",
        "to_account": "TV894n49MhGh3HgqEFHEeSc6LAZmVfUfjyfgijUcphTiuGuMbN7F",
        "amount": {
          "amount": 1000000,
          "asset_id": 0
        },
        "memo": "To: TVMmt18T..."
       }
     ],
     "fee": {
       "amount": 10000,
       "asset_id": 0
     },
     "created_time": "2018-09-11T08:52:58",
     "received_time": "2018-09-11T08:52:58",
     "extra_addresses": [
       "TVMmt18TszmdjTvoj2zWddjeb61U1VR2ZnE"
    ]

# wallet_get_account_public_address
|  Client  |   Method invocation                                                                             |
|--------  |   -------                                                                                       |
| Console  |   wallet_get_account_public_address account                                                     |
| RPC      |   {"jsonrpc":"2.0","id":43,"method":"wallet_get_account_public_address","params":[account]}     |
# Example
    >>> wallet_get_account_public_address zhj
    "TVMmt18TszmdjTvoj2zWddjeb61U1VR2ZnE"

# wallet_get_transaction
|  Client  |   Method invocation                                                                             |
|--------  |   -------                                                                                       |
| Console  |   wallet_get_transaction transaction_id_prefix                                                  |
| RPC      |   {"jsonrpc":"2.0","id":26,"method":"wallet_get_transaction","params":["transaction_id_prefix"]}   |
# Example
    >>> wallet_get_transaction
    transaction_id: a61a11601ddf3bab1a8888b790d4a4784fd69570
    TIMESTAMP           BLOCK     FROM                                                                    TO                                                                      
    AMOUNT                  MEMO                                        FEE                 ID
    =======================================================================================================
    2018-09-11T09:25:40 PENDING   total                                                                   zhj                                                                     
    10.00000 TV             To: TVMmt18T...0.10000 TV          a61a1160

# blockchain_get_block_transactions
|  Client  |   Method invocation                                                                             |
|--------  |   -------                                                                                       |
| Console  |   blockchain_get_block_transactions block                                                       |
| RPC      |   {"jsonrpc":"2.0","id":2,"method":"blockchain_get_block_transactions","params":["block"]}      |
# Example
    >>> blockchain_get_block_transactions 4576
    [[
    "a61a11601ddf3bab1a8888b790d4a4784fd69570",{
      "trx": {
        "expiration": "2018-09-11T10:25:40",
        "sub_account": "",
        "sub_inport_asset": {
          "amount": 0,
          "asset_id": 0
        },
        "operations": [{
            "type": "withdraw_op_type",
            "data": {
              "balance_id": "TV4FK62R56hvjEzpHbz9NHLykufiyfMSRjJ",
              "amount": 1010000,
              "claim_input_data": ""
            }
          },{
            "type": "deposit_op_type",
            "data": {
              "amount": 1000000,
              "condition": {
                "asset_id": 0,
                "slate_id": 0,
                "type": "withdraw_signature_type",
                "balance_type": "withdraw_common_type",
                "data": {
                  "owner": "TVMmt18TszmdjTvoj2zWddjeb61U1VR2ZnE"
                }
              }
            }
          }
        ],
        "result_trx_type": "origin_transaction",
        "result_trx_id": "0000000000000000000000000000000000000000",
        "signatures": [
          "20591e413acd067475f8810f7ddd8b031d5b5c4532cc23a37b5ef168585a4f07e868bbbc8cb3da199768dc550736b00506be6291eff3f27d17bf7673ece043e183"
        ]
      },
      "signed_keys": [],
      "deposits": [[
          0,
          1000000
        ]
      ],
      "withdraws": [[
          0,
          1010000
        ]
      ],
      "yield": [],
      "deltas": [[
          0,[[
              0,
              -1010000
            ]
          ]
        ],[
          1,[[
              0,
              1000000
            ]
          ]
        ]
      ],
      "required_fees": {
        "amount": 0,
        "asset_id": 0
      },
      "alt_fees_paid": {
        "amount": 0,
        "asset_id": 0
      },
      "balance": [[
          0,
          10000
        ]
      ],
      "delegate_vote_deltas": [],
      "imessage_length": 0,
      "skipexec": false,
      "chain_location": {
        "block_num": 4576,
        "trx_num": 0
       }
      }
     ]
    ]

# blockchain_get_block_count
|  Client  |   Method invocation                                                                             |
|--------  |   -------                                                                                       |
| Console  |   blockchain_get_block_count                                                                    |
| RPC      |   {"jsonrpc":"2.0","id":2,"method":"blockchain_get_block_count","params":[]}                    |
# Example
    >>>  blockchain_get_block_count
    4620

# blockchain_get_balance
|  Client  |   Method invocation                                                                             |
|--------  |   -------                                                                                       |
| Console  |   blockchain_get_balance  balance_id                                                                  |
| RPC      |   {"jsonrpc":"2.0","id":2,"method":"blockchain_get_balance","params":["balance_id"]}                    |
# Example
     >>> blockchain_get_balance
     balance_id: TV4FK62R56hvjEzpHbz9NHLykufiyfMSRjJ
     {
        "condition": {
        "asset_id": 0,
        "slate_id": 0,
        "type": "withdraw_signature_type",
        "balance_type": "withdraw_common_type",
        "data": {
            "owner": "TVGdRwwihh8SrH3YAwY6QbbrWZd87ncw5g"
        }
      },
     "balance": "20999796968000",
     "snapshot_info": {
       "original_address": "TVGdRwwihh8SrH3YAwY6QbbrWZd87ncw5g",
       "original_balance": "21000000000000"
     },
     "deposit_date": "1970-01-01T00:00:00",
     "last_update": "2018-09-11T09:25:40",
     "meta_data": null
    }

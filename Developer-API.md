* [wallet_open](Developer-API#wallet_open)
* [wallet_close](Developer-API#wallet_close)
* [wallet_create](Developer-API#wallet_create)
* [wallet_unlock](Developer-API#wallet_unlock)
* [wallet_get_info](Developer-API#wallet_get_info)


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
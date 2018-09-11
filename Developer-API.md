* [wallet_open](Developer-API#wallet_open)
* [wallet_close](Developer-API#wallet_close)
* [wallet_create](Developer-API#wallet_create)
* [wallet_unlock](Developer-API#wallet_unlock)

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
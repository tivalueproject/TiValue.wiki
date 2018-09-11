* [wallet_open](Developer-API#wallet_open)
* [wallet_close](Developer-API#wallet_close)

# wallet_open
|  Client  |   Method invocation                                                         |
|--------  |   -------                                                                   |
| Console  |   wallet_open wallet_name                                                   |
| RPC      |   {"jsonrpc":"2.0","id":2,"method":"wallet_open","params":["wallet_name"]}  |
# Example
    (wallet closed) >>> wallet_open testsy
    OK

# wallet_close
|  Client  |   Method invocation                                                         |
|--------  |   -------                                                                   |
| Console  |   wallet_close                                                              |
| RPC      |   {"jsonrpc":"2.0","id":6,"method":"wallet_close","params":[]}              |
# Example
    testsy (locked) >>> wallet_close
    OK

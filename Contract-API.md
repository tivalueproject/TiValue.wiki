## Contract Operation API
* [compile_contract](Contract-API#compile_contract)
* [register_contract](Contract-API#register_contract)
* [call_contract](Contract-API#call_contract)
* [call_contract_offline](Contract-API#call_contract_offline)

## Token Contract API
* [tokenInfo](Contract-API#tokenInfo)
* [balanceOf](Contract-API#tokenInfo)
* [transfer](Contract-API#transfer)
* [users](Contract-API#users)

### compile_contract
|  Client  |   Method                                                                                        |
|--------  |   -------                                                                                       |
| Console  |   compile_contract   "The path of contract file"                                                |
| RPC      |   {"jsonrpc":"2.0","id":1,"method":"compile_contract","params":["The path of contract file"]}   |

### Example
    >>> compile_contract F:\TiChain\smartcontract\OEC\token_oec.glua
    compile using time 0.356034s
    F:/TiChain/smartcontract/OEC/token_oec.gpc

### register_contract
|  Client  |   Method                                                                                        |
|--------  |   -------                                                                                       |
| Console  |   register_contract "account" "The path of compiled contract file" TV 1                                               |
| RPC      |   {"jsonrpc":"2.0","id":1,"method":"register_contract","params":["account" "The path of compiled contract file" TV 1]}   |

### Example
    >>> register_contract lyy F:/TiChain/smartcontract/OEC/token_oec.gpc TV 1
    "CONDfoTAFbZWTUeeZZ6nkmv7A2J4mxTGoVej"

### call_contract
|  Client  |   Method                                                                                        |
|--------  |   -------                                                                                       |
| Console  |   call_contract "contract address" "account" "contract method" "contract params" TV 1                                               |
| RPC      |   {"jsonrpc":"2.0","id":1,"method":"call_contract","params":["contract address" "account" "contract method" "contract params" TV 1]}   |

### Example
    >>> call_contract CONDfoTAFbZWTUeeZZ6nkmv7A2J4mxTGoVej lyy init_token OrganicEcologicalChain,OEC,10000000000000,100000 TV 1
    arg:	OrganicEcologicalChain,OEC,10000000000000,100000 {"index": 0, "entry_id": "86a6e47212964d5681e691a2edb8d28d1bc9da7d",...  "extra_addresses": []}

### call_contract_offline
|  Client  |   Method                                                                                        |
|--------  |   -------                                                                                       |
| Console  |   call_contract_offline "contract address" "account" "contract method" "contract params" TV 1                                               |
| RPC      |   {"jsonrpc":"2.0","id":1,"method":"call_ccall_contract_offlinentract","params":["contract address" "account" "contract method" "contract_params" TV 1]}   |

### Example
    >>> call_contract_offline CONDfoTAFbZWTUeeZZ6nkmv7A2J4mxTGoVej lyy tokenInfo "" TV 1
    "{\"admin\":\"TVHPThxFu523wN3Lnc7tmMTwgQddH9QH7j\",\"precision\":100000,\"tokenName\":\"OrganicEcologicalChain\",\"tokenSymbol\":\"OEC\",\"totalSupply\":10000000000000}"

### tokenInfo
|  Client  |   Method                                                                                        |
|--------  |   -------                                                                                       |
| Console  |   call_contract_offline "contract address" "account" tokenInfo "" TV 1                                                |
| RPC      |   {"jsonrpc":"2.0","id":1,"method":"call_contract_offline","params":["contract address" "account" tokenInfo "" TV 1]}   |

### Example
    >>> call_contract_offline CONDfoTAFbZWTUeeZZ6nkmv7A2J4mxTGoVej lyy tokenInfo "" TV 1
    "{\"admin\":\"TVHPThxFu523wN3Lnc7tmMTwgQddH9QH7j\",\"precision\":100000,\"tokenName\":\"OrganicEcologicalChain\",\"tokenSymbol\":\"OEC\",\"totalSupply\":10000000000000}"

### balanceOf
|  Client  |   Method                                                                                        |
|--------  |   -------                                                                                       |
| Console  |   call_contract_offline "contract address" "account" balanceOf "account address" TV 1                                               |
| RPC      |   {"jsonrpc":"2.0","id":1,"method":"call_contract_offline","params":["contract address" "account" balanceOf "account address" TV 1]}   |

### Example
    >>> call_contract_offline CONDfoTAFbZWTUeeZZ6nkmv7A2J4mxTGoVej lyy balanceOf TVHPThxFu523wN3Lnc7tmMTwgQddH9QH7j TV 1
amount: 	10000000000000 "10000000000000"

### transfer
|  Client  |   Method                                                                                        |
|--------  |   -------                                                                                       |
| Console  |   call_contract "contract address" "account" transfer "to_address,amount[,note]" TV 1                                               |
| RPC      |   {"jsonrpc":"2.0","id":1,"method":"call_contract","params":["contract address" "account" transfer "to_address,amount[,note]" TV 1]}   |

### Example
    >>> call_contract CONDfoTAFbZWTUeeZZ6nkmv7A2J4mxTGoVej lyy transfer TVHPThxFu523wN3Lnc7tmMTwgQddH9QH7j,100000,test TV 1
    {"index": 0, "entry_id": "86a6e47212964d5681e691a2edb8d28d1bc9da7d",...  "extra_addresses": []}

### users
|  Client  |   Method                                                                                        |
|--------  |   -------                                                                                       |
| Console  |   call_contract_offline "contract address" "account" users "user_number,offset" TV 1                                               |
| RPC      |   {"jsonrpc":"2.0","id":1,"method":"call_ccall_contract_offlinentract","params":["contract address" "account" users "user_number,offset" TV 1]}   |

### Example
    >>> call_contract_offline CONDfoTAFbZWTUeeZZ6nkmv7A2J4mxTGoVej lyy users "1,2" TV 1
    "{"TVHPThxFu523wN3Lnc7tmMTwgQddH9QH7j\"}"
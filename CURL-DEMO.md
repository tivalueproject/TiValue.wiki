Environment: Linux Ubuntu 16.04 x64

1. Start the process **tiValue** with the option:

   _tiValue --rpcuser=admin --rpcpassword=123456 --httpdendpoint=127.0.0.1:8080 --daemon_

2. Generate the authorization part, for example:

   _echo -n "admin:123456"|base64_

   Output: YWRtaW46MTIzNDU2

   The format of Authorization should be **"random six number"+base64(rpcuser:rpcpassword)**, e.g. 000000YWRtaW46MTIzNDU2

3. Execute the curl command:

**Ubuntu:**

   _curl -H "Content-Type:application/json" -H "Authorization: 000000YWRtaW46MTIzNDU2" -X POST -d '{"jsonrpc": "2.0", "id":1, "method": "info", "params": [] }' http://127.0.0.1:8080/rpc_

**windows powershell：**

   _curl -H "Content-Type:application/json" -H "Authorization: 000000YWRtaW46MTIzNDU2" -X POST -d '{\\"jsonrpc\\": \\"2.0\\", \\"id\\":1, \\"method\\": \\"info\\", \\"params\\": [] }' http://127.0.0.1:8080/rpc_

   Output: {"id":1,"result":{"blockchain_head_block_num":77874,...}}
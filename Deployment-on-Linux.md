1. Copy the **__tiValue__** file into Linux.
2. Change permission of tiValue: chmod 755 tiValue.
3. Create a data folder tvdb in any file.
   For example in /home
4. Execute: ./tiValue --data-dir=/home/tvdb in the directory that contains tvValue and then exit.
5. A config.json will be generated in tvdb folder, modify the rpc node as follows:

`   "rpc": {`
     `"enable": true,`
     `"enable_cache": true,`
     `"rpc_user": "RPC user name",`
     `"rpc_password": "RPC password"`
`"rpc_endpoint": "Local IP address: 63695",`
     `"httpd_endpoint": "127.0.0.1:0",`
     `"encrypted_rpc_endpoint": "127.0.0.1:0",`
     `"encrypted_rpc_wif_key": "",`
     `"htdocs": "./htdocs"`
   `},`

`Note: If the application and wallet are in the same LAN, internal network IP is recommended.`

6. Execute: nohup ./tiValue --data-dir=/home/tvdb --daemon & in the directory that contains tvValue.
7. Now the wallet has been started, we have to create a formal wallet inside the wallet: create wallet name & password.
Note: The wallet name will be used later when connecting the wallet.
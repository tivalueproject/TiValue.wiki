Ubuntu 16.04 64-bit
1. Create a configuration file 

   _sudo vim /etc/systemd/system/tivalue.service_

2. Add the following content into tivalue.service:

	   [Unit]
	   Description=Ti-Value Node
	   After=network.target

	   [Service]
	   Type=simple
	   PIDFile=/TiValue/tivalue.pid

	   User=root
	   Group=root

	   ExecStart=/root/TiValue/tiValue --rpcuser=admin --rpcpassword=123456 --httpdendpoint=127.0.0.1:8080 --daemon
	   KillSignal=15
	   Restart=always

	   [Install]
	   WantedBy=multi-user.target

3. Start the service:

   _sudo systemctl start tivalue_

4. Check the status:

   _sudo systemctl status tivalue_

  	Output:


	   tivalue.service - Ti-Value Node

	   Loaded: loaded (/etc/systemd/system/tivalue.service; disabled; vendor preset: enabled)

	   Active: active (running) since Mon 2017-12-11 08:15:33 UTC; 10s ago

	   Main PID: 1131 (tiValue)

	   CGroup: /system.slice/tivalue.service

			   └─1131 /root/TiValue/tiValue --rpcuser=admin --rpcpassword=123456 --httpdendpoint=127.0.0.1:8080 --daemon

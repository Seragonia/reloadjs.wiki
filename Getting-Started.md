# 1. Getting Started

For this guide, let us imagine that we want to connect two machines via this implementation of RELOAD.js.
Initially, this guide will present how to do it locally, then directly online in a more complex network.

## 1.1. Installing

First, you must download the latest release on the GitHub in zip or via the following command line (git must be in the environment variables):
```bash
> git clone https://github.com/Seragonia/reloadjs.git
```
Next, install the project dependencies. To do this, place yourself in the folder, and then run the following command:
```bash
> # cd reloadjs
> npm i
```
Test if the project starts. If you get a similar message, then it's okay.
```
> node reload.js
[ERROR   | 12:03:15] : You must launch RELOADjs with a -i (network interface) parameter. Please select one interface name :
[INFO    | 12:03:15] : Wi-Fi:XXX.XXX.XXX.XXX
[INFO    | 12:03:15] : Loopback Pseudo-Interface 1:127.0.0.1
```

## 1.2. Command line options
This implementation requires specifying one parameter when starting the application, and others are optional:
* **-i [_interface-name_]** : As presented in the previous logs, this argument allows to choose on which interface RELOAD.js will listen.
* **--overlay-name [_name_]** : This option allows you to directly choose the name of the overlay to join when the configuration file has several overlays.
* **--port [_port_number_]**: This option changes the default port used by a RELOAD.js instance (6084).
* **--first**: Use this option to launch the bootstrap peer (BP).
* **-e**: use this option to erase stored cache or certificate for the given _--overlay-name_ value (this second option is mandatory with _-e_).
* **--id [_id_]**: With this option, you can manually choose the peer's ID. Remember to use the -e option if you have already generated a certificate for this port, so that the changes take effect.

## 1.3. RELOAD.js Configuration
In RELOAD.js, you will find two configuration files to configure your use of the solution. 
### 1.3.1. /utils/clientConfig.json
Here you can configure some options used locally to generate certificates or logs.

| Option Name | Description |
| ------------ | ------------- |
| **logOptions** | This option allows you to enable or disable different log levels. <br> - debug <br> - info <br> - error <br> - warning |
| **logTypes** | NOT BINDED YET. |
| **selfSignedCertificate** | Information required to create a self-signed certificate. Be careful, the common name must be the same for all peers in the same RELOAD network. |
| **multipleNodeID** | This number indicates how many nodeID are generated while creating the local selfsigned certificate. |

### 1.3.2. /utils/config.json
Here you can configure options used to connect the network.

| Option Name | Description |
| ------------ | ------------- |
| **listenport** | (Default: 6084). The default port used if RELOAD.js is launched without the --port option |
| **modeClient** | Set it to True to launch a RELOAD.js instance in Client mode (a client does not route messages). |
| **forceLocalConfig** | (Default: true). If set to true, Reload will use the local overlay configuration file `(/config-reload-selfsigned.xml)`. Else, it will use the RELOAD.js configuration server which is the **overlay-name** value (see below). |
| **stunServer1/<br>stunServer2** | Two STUN serveur Urls to be used during Attach Procedures (a complete list of public/free STUN servers can be used [here](https://gist.github.com/mondain/b0ec1cf5f60ae726202e). |
| **overlayName** | (Default: 'localhost'). The name of the overlay you want to join. According to the RFC, this name is also the configuration server Name. E.g., if your server is 192.168.1.34, then the overlay name **SHOULD** be the IPv4 address. |

### 1.3.3. Overlay Configuration file
If you want to edit or create the Overlay Configuration file, please read the [Configuration Guide](https://github.com/Seragonia/reloadjs/wiki/Configuration-Guide).

### 1.4. Start the Bootstrap peer
The bootstrap peer is the first node to join an overlay. He's the one who creates it. Since the RFC does not define a method to define whether a peer is a BP, this implementation proposes to use the `--first` option. In this section, we will start the bootstrap peer so that it starts listening.
Since each computer can have different interfaces names, begin with this command :
```bash
> node reload.js --first
```
You will see something like this : 
```
> node reload.js
[ERROR   | 14:34:06] : You must launch RELOADjs with a -i (network interface) parameter. Please select one interface name :
[INFO    | 14:34:06] : lo:127.0.0.1
[INFO    | 14:34:06] : ens3:???
[INFO    | 14:34:06] : tun0:???
```
To start, take the name of the interface with IP address 127.0.0.1, or if you want to test directly on the network, take the one you want to use.
We then obtain the following command: 
```bash
> node reload.js --first -i lo
```
You should then see logs as follows:
```
[INFO    | 14:53:40] : Starting RELOADjs...
[INFO    | 14:53:40] : Self signed certificate sucessfully loaded.
[INFO    | 14:53:40] : Parsing the configuration file...
[INFO    | 14:53:40] : No cache found for the 'testOverlay.com1' overlay.
[INFO    | 14:53:40] : Overlay signature detected! Checking the overlay signature...
[INFO    | 14:53:40] : Signature OK!
[INFO    | 14:53:40] : Checking all the attributes...
[INFO    | 14:53:40] : 2 root certificate(s) (X.509v3) loaded for the selected overlay.
[INFO    | 14:53:40] : Generating the user self-signed certificate...
[WARNING | 14:53:40] : Only the SHA1 digest is currently supported by this implementation
[INFO    | 14:53:42] : Calculated NODE-ID (0) : 227e17eddd4376c5
...
[ NodeID { id: '227e17eddd4376c5', destinationType: 1 },
  ...
]
[INFO    | 14:53:42] : Certificate sucessfully created.
[INFO    | 14:53:42] : Checking all kinds signature...
[INFO    | 14:53:42] : Kinds signatures OK!
[INFO    | 14:53:42] : Attributes OK!
[INFO    | 14:53:42] : Starting the bootstrapping.
[INFO    | 14:53:42] : Starting TURN server (127.0.0.1:6084)
```
The BP is now listening!
### 1.5. Start a peer
Now we want to create a peer who will connect to the BP. 
To do this, we will simply remove the --first option, and specify a different port. It is not necessary to change the port if you launch the client on another machine, since the port will not be used by the BP.
```bash
> node reload.js -i 'lo' --port 9040
```
You should then see logs as follows:
```
...
[INFO    | 15:28:57] : Connected to the bootstrap peer (127.0.0.1:6084)
[INFO    | 15:28:57] : Sending attach request with the local node id.
[INFO    | 15:28:57] : Attach Answer received from XXXXXXXX.
[INFO    | 15:28:57] : ICE: Add new connection (XXXXXXXX)
```
The peer is now connected!
### 1.6. Connect peers from different networks
To connect three peers together from different networks, you must:
* Create the BP on a machine that will be directly accessible by both peers.
* Add the IP address of the BP in the known list of bootstrap-peers or if `forceLocalConfig == false`, in the configuration file placed on the server.

Launch the BP first, then the peers by choosing a network interface connected to the global network (ens3, Wi-Fi...).
You should see logs indicating pings between the different peers. If so, then you have connected your peers correctly!
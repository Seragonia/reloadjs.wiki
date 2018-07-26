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
You should then get logs as follows:
<details> 
  <h2>Q1: What is the best Language in the World?</h2>
   <p> <li>A1: JavaScript </li>
```
[INFO    | 14:53:40] : Starting RELOADjs...
[INFO    | 14:53:40] : Self signed certificate sucessfully loaded.
[INFO    | 14:53:40] : Parsing the configuration file...
[DEBUG   | 14:53:40] : Loading the testOverlay.com1 overlay.```</p> 
</details>

<details>
    <summary>AAAA</summary>
    <p>
```
[INFO    | 14:53:40] : Starting RELOADjs...
[INFO    | 14:53:40] : Self signed certificate sucessfully loaded.
[INFO    | 14:53:40] : Parsing the configuration file...
[DEBUG   | 14:53:40] : Loading the testOverlay.com1 overlay.
[INFO    | 14:53:40] : No cache found for the 'testOverlay.com1' overlay.
[INFO    | 14:53:40] : Overlay signature detected! Checking the overlay signature...
[INFO    | 14:53:40] : Signature OK!
[DEBUG   | 14:53:40] : Configuration file have at least the minimal configuration required.
[DEBUG   | 14:53:40] : Overlay timestamp is valid.
[INFO    | 14:53:40] : Checking all the attributes...
[DEBUG   | 14:53:40] : Loading a X.509v3 certificate(s) from the configuration file.
[DEBUG   | 14:53:40] : Successfully loaded certificate.
[DEBUG   | 14:53:40] : Loading a X.509v3 certificate(s) from the configuration file.
[DEBUG   | 14:53:40] : Successfully loaded certificate.
[INFO    | 14:53:40] : 2 root certificate(s) (X.509v3) loaded for the selected overlay.
[DEBUG   | 14:53:40] : Adding bootstrap node candidate: bootstrap-node(192.168.1.18:6084)
[DEBUG   | 14:53:40] : Adding bootstrap node candidate: bootstrap-node(51.38.176.180:6084)
[DEBUG   | 14:53:40] : SubjectName of the self-signed certificate : reloadjs:51.38.176.1806084
[INFO    | 14:53:40] : Generating the user self-signed certificate...
[WARNING | 14:53:40] : Only the SHA1 digest is currently supported by this implementation
[INFO    | 14:53:42] : Calculated NODE-ID (0) : 227e17eddd4376c5
[INFO    | 14:53:42] : Calculated NODE-ID (1) : 307660a17b66db99
[INFO    | 14:53:42] : Calculated NODE-ID (2) : 6dc6745d1ccd778a
[INFO    | 14:53:42] : Calculated NODE-ID (3) : e6cb739121dcba80
[INFO    | 14:53:42] : Calculated NODE-ID (4) : 591f9150f566b665
[ NodeID { id: '227e17eddd4376c5', destinationType: 1 },
  NodeID { id: '307660a17b66db99', destinationType: 1 },
  NodeID { id: '6dc6745d1ccd778a', destinationType: 1 },
  NodeID { id: 'e6cb739121dcba80', destinationType: 1 },
  NodeID { id: '591f9150f566b665', destinationType: 1 } ]
[DEBUG   | 14:53:42] : Certificate :
-----BEGIN CERTIFICATE-----
MIIDXDCCAkSgAwIBAgIBATANBgkqhkiG9w0BAQUFADBgMREwDwYDVQQDEwhyZWxv
YWRqczELMAkGA1UEBhMCZnIxDzANBgNVBAgTBmZyYW5jZTEPMA0GA1UEBxMGQ2hv
bGV0MQ0wCwYDVQQKEwR0ZXN0MQ0wCwYDVQQLEwR0ZXN0MB4XDTE4MDcyNjEyNTM0
MloXDTE5MDcyNjEyNTM0MlowYDERMA8GA1UEAxMIcmVsb2FkanMxCzAJBgNVBAYT
AmZyMQ8wDQYDVQQIEwZmcmFuY2UxDzANBgNVBAcTBkNob2xldDENMAsGA1UEChME
dGVzdDENMAsGA1UECxMEdGVzdDCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoC
ggEBAJMVPiI3CUYqX7IebNMzkf6hDGitz/XjOSaKlWa3OvsQ5yozUEvDwCoeK67b
98XztlZSzkHnJGi6ZHTPmyfJBvK0UgWuctJBcMuDJ/vuhI5OAAlpPn9n3Lpz0Nio
iSLpke8z4IbGsnn9U3Pb/Ipo37IQUzDgxQ6tyOGo3svQTSSKlZfQeMOaPmMNUF/X
49RTKFSJNKj7rUUNcKgs1VwKwHF85xFtGsZJxdc2lAEwlGZjKudIC3o98RBdxAQf
5yOFZrTxvcCX0M+ZCd6l+0XNI5OL2d8xqUmHJHsjpF6bfa6bWRgthUE1SXXYV2Gt
8T73u33Egk7kgC6W7CoeSNO1cOcCAwEAAaMhMB8wHQYJKoZIhvcNAQkCBBAyMjdl
MTdlZGRkNDM3NmM1MA0GCSqGSIb3DQEBBQUAA4IBAQBUWW7h2r5QOWdOBDaln8lT
nw0KF7ghFC1+1aXOIW5gqRJM0bicxl41Li9CMAik90sazQzsX69c3y5ypdOVQIV9
g4Zkq+INHHD5nihPRtS5GFbmclVBgyNpvIejvN8W3tzvgwYgi/lyz7cNWxLHuGeF
4Cq2YLfM27gxNgDFysqiWjRum+IV0ze4SriStTh0erVQgZb6YZaNAQq3RoFl2mLB
uOlWm1DL69yBbDA+/rKf/dLHNhf6zchN0Jmd6pMqrxcOg8rRj4s03Uj4a2mFmToI
EXTYzuZrCwBRTkw+oln+jzJe9qhw6yxE34QnhfCVhZBYxUgHt5QmK0w9AiBZGUty
-----END CERTIFICATE-----

[INFO    | 14:53:42] : Certificate sucessfully created.
[INFO    | 14:53:42] : Checking all kinds signature...
[INFO    | 14:53:42] : Kinds signatures OK!
[INFO    | 14:53:42] : Attributes OK!
[INFO    | 14:53:42] : Starting the bootstrapping.
[INFO    | 14:53:42] : Starting TURN server (51.38.176.180:3478)
[DEBUG   | 14:53:42] : Node listener launched.
```
  </p></details>

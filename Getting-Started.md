# 1.1. Getting Started

For this guide, let us imagine that we want to connect two machines via this implementation of RELOAD.js.
Initially, this guide will present how to do it locally, then directly online in a more complex network.

## 1.1.1. Installing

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
[ERROR   | 12:03:15] : You must launch RELOADjs with a -i (network interface) parameter. Pleas
e select one interface name :
[INFO    | 12:03:15] : Wi-Fi:XXX.XXX.XXX.XXX
[INFO    | 12:03:15] : Loopback Pseudo-Interface 1:127.0.0.1
```

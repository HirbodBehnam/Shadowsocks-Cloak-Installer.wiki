Tested with [iperf3](https://iperf.fr). Cipher is `aes-128-gcm`

### Client server:
Location: Germany

Datacenter: Eonix

Virtualization: KVM

CPU: 1 Core @ 2100 MHz

Ram: 512 MB

### Host Server:
Location: Germany

Datacenter: myLoc managed IT AG	

Virtualization: VMWare

CPU: 2 Core @ 3400 MHz

Ram: 2 GB

## Results
|                 |     Sender    |    Receiver    |
|-----------------|:-------------:|:--------------:|
| Normal TCP      | 281 Mbits/sec | 279 Mbits/sec  |
| Normal SS       | 192 Mbits/sec | 189 Mbits/sec  |
| V2ray Websocket | 164 Mbits/sec | 161 Mbits/sec  |
| Cloak           | 191 Mbits/sec | 154 Mbits/sec  |
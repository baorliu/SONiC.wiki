###### Revision

| Rev |     Date    |       Author       | Change Description                |
|:---:|:-----------:|:------------------:|-----------------------------------|
| 0.1|  03/07/2025  |     Baorong Liu    | Initial version                   |

# Overview

This note describe a method to debug bfd_responder or similar bfd component using Scapy. With Scapy and its BFD module, you can craft any BFD packet (change BFD state, specify discriminator etc.) and send it into your DUT.


# launch Scapy, craft BFD packet and send it out

$ sudo scapy

\>>> from scapy.contrib.bfd import BFD

## IP packet
```
>>> bfd6=IPv6(src='fc00:1::32', dst='3000:3000:1::3000', version=6, hlim=255, nh=17, tc=192)/UDP(dport=4784,sport=9009)/BFD(sta=3)
>>> bfd6.show()
###[ IPv6 ]### 
  version= 6
  tc= 192
  fl= 0
  plen= None
  nh= UDP
  hlim= 255
  src= fc00:1::32
  dst= 3000:3000:1::3000
###[ UDP ]### 
     sport= 9009
     dport= 4784
     len= None
     chksum= None
###[ BFD ]### 
        version= 1
        diag= 0
        sta= 3
        flags= 
        detect_mult= 0x3
        len= 0x18
        my_discriminator= 286331153
        your_discriminator= 572662306
        min_tx_interval= 1000000000
        min_rx_interval= 1000000000
        echo_rx_interval= 1000000000

>>> send(bfd6)
.
Sent 1 packets.
>>>
```
## Ethernet packet
```
>>> eth6=Ether(dst='06:ad:ff:aa:04:b0',src='1a:b4:1b:ed:d2:7c')/IPv6(src='fc00:1::32', dst='3000:3000:1::3000', version=6, hlim=255, nh=17, tc=192)/UDP(dport=4784,sport=9009)/BFD(sta=3)
>>> eth6.show()
###[ Ethernet ]### 
  dst= 06:ad:ff:aa:04:b0
  src= 1a:b4:1b:ed:d2:7c
  type= IPv6
###[ IPv6 ]### 
     version= 6
     tc= 192
     fl= 0
     plen= None
     nh= UDP
     hlim= 255
     src= fc00:1::32
     dst= 3000:3000:1::3000
###[ UDP ]### 
        sport= 9009
        dport= 4784
        len= None
        chksum= None
###[ BFD ]### 
           version= 1
           diag= 0
           sta= 3
           flags= 
           detect_mult= 0x3
           len= 0x18
           my_discriminator= 286331153
           your_discriminator= 572662306
           min_tx_interval= 1000000000
           min_rx_interval= 1000000000
           echo_rx_interval= 1000000000

>>> sendp(eth6, iface='PortChannel1023')
.
Sent 1 packets.
>>> 
```
## How to get mac address and interface if you want to send Ethernet packet
### get route information
```
$ show ipv6 route  | grep 3000
K>*3000:3000:1::3000/128 [0/1024] via fc00::8a, PortChannel1023, 00:14:08
K>*3000:3000:2::3000/128 [0/1024] via fc00::8a, PortChannel1023, 00:14:08
K>*3000:3000:3::3000/128 [0/1024] via fc00::8a, PortChannel1023, 00:14:08
K>*3000:3000:4::3000/128 [0/1024] via fc00::8a, PortChannel1023, 00:14:08
```
```
$ show ndp | grep fc00::8a
fc00::8a                   06:ad:ff:aa:04:b0  PortChannel1023  -       REACHABLE
```

# Check BFD packet in the bfd_responder
## default bfd_responder log file
inside ptf container, find /tmp/bfd_responder.out.log
## modify your bfd_responder.py to print out packet received or it send out with timestamp
```
    def extract_bfd_info(self, data):
        # remote_mac, remote_ip, request_ip, op_type
        now = datetime.datetime.now()
        timestr = now.strftime("%Y-%m-%d %H:%M:%S.%f")
        ether = scapy2.Ether(data)
        print(timestr, "bfd_responder received packet len:", len(data), "BFD", len(ether.payload.payload))
        ether.show()
```
output in the /tmp/bfd_responder.out.log
```
('2025-03-07 22:26:26.401802', 'bfd_responder received packet len:', 86, 'BFD', 32)
###[ Ethernet ]###
  dst       = 06:ad:ff:aa:04:b0
  src       = 1a:b4:1b:ed:d2:7c
  type      = 0x86dd
###[ IPv6 ]###
     version   = 6L
     tc        = 192L
     fl        = 0L
     plen      = 32
     nh        = UDP
     hlim      = 255
     src       = fc00:1::32
     dst       = 3000:3000:1::3000
###[ UDP ]###
        sport     = 9009
        dport     = 4784
        len       = 32
        chksum    = 0xa288
###[ Raw ]###
           load      = ' \xc0\x03\x18\x11\x11\x11\x11"""";\x9a\xca\x00;\x9a\xca\x00;\x9a\xca\x00'

```
## redirect stdout (python print) to a different file and print out packet right after it receives it
Because file buffer, the printout in the script might not be seen immediately in the log file, this may confuse you when you send packet manually from Scapy. To see the print out after you send each packet, you can call flush() after each packet printout. 
```
import sys
...
origin_stdout = sys.stdout
f = open("/tmp/bfd_responder.log","w")
sys.stdout = f
...
bfd_pkt.show()
f.flush()

...
f.close()
sys.stdout = origin_stdout
```
## Checking bfd_responder error
the error information is in /tmp/bfd_responder.err.log
example for incomplete packet:
```
Traceback (most recent call last):
  File "/opt/bfd_responder.py", line 205, in <module>
    main()
  File "/opt/bfd_responder.py", line 200, in main
    p.poll()
  File "/opt/bfd_responder.py", line 80, in poll
    self.responder.action(self.mapping[handler])
  File "/opt/bfd_responder.py", line 92, in action
    data)
  File "/opt/bfd_responder.py", line 127, in extract_bfd_info
    bfdpkt = BFD(ether.payload.payload.payload.load)
  File "/usr/local/lib/python2.7/dist-packages/scapy/packet.py", line 1070, in __getattr__
    raise AttributeError, attr

```
##Displaying Packets
* Change into working directory and run: 

```
sudo zbscapy
```
    * NOTE: sudo is necessary to access the KillerBee dongle unless you have updated your Device Rules.

* Import file

```
inf = 'file.pcap'
data = kbrdpcap(inf)
```

* Show one packet

```
data[0]
data[0].summary()
```

* Show all packets - these are the raw bytes

```
for e in data: print e
```

* Show all packets - this will error because it is not a string, thus we need other ways to print it out

```
for e in data: print e.encode('hex')
```

* Show all packets with summary

```
for e in data: print e.summary()
```

* Show all packets with parsed fields

```
for e in data: print repr(e) + '\n'
```

* Show all packets with parsed fields

```
for e in range(len(data)): 
    print "Packet",str(e) + ":\n" + repr(data[e]),'\n'
```

## Capture Live Data
* Identify KillerBee Dongle using KillerBee functions: 

```
zbdev
```
     * NOTE: To identify the device you will need to note one of the colon delimited numbers under the "Dev" header. Example: 1:3`

* Identify KillerBee Dongle using kbutils

```
kbutils.devlist()
kbutils.devlist()[0][0]
```
    * NOTE: The second command actually returns a reference to the first dongle in the list of lists which can be passed into functions.

* Find ZigBee network
```
brpkt = Dot15d4()/Dot15d4Cmd(cmd_id='BeaconReq',dest_addr=0xffff)
kb_send = KillerBee(device=kbutils.devlist()[0][0])
for e in range(11,27):
    print "Channel:",e
    kb_send.set_channel(e)
    dp = kbsrp1(brpkt,iface=kb_send,timeout=1)
    if dp: print dp.show()
```

* Sniff ZigBee packets:

```
data = kbsniff(iface=devlist()[0][0],count=5,channel=25)
```

* Get summary of collected packets:

```
data.display()
```

* Send one of those packets:

```
kbsendp(data[0],iface=kbutils.devlist()[0][0],channel=24)
```

* Resend captured packets but only pick those packets with a Network Layer.
```
kb_send = KillerBee(device=kbutils.devlist()[0][0])
kb_send.set_channel(25)
for e in data:
    if e.haslayer(ZigbeeNWK):
        kbsendp(e,iface=kb_send,inter=1,count=1)
```

* Search data for Network key and modify for using in Wireshark and other tool input by selecting the 'key' key field from the returned dictionary values.

```
kbgetnetworkkey(data)
''.join(kbgetnetworkkey(data)['key'].split(':'))
```
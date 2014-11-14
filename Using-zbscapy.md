##Displaying Packets
* Change into working directory and run: 

    `sudo zbscapy`<br>
    `NOTE: sudo is necessary to access the KillerBee dongle unless you have updated your Device Rules.`

* Import file

    `inf = 'file.pcap'`<br>
    `data = kbrdpcap(inf)`

* Show one packet

    `data[0]`<br>
    `data[0].summary()`

* Show all packets - these are the raw bytes

    `for e in data: print e`

* Show all packets - this will error because it is not a string, thus we need other ways to print it out

    `for e in data: print e.encode('hex')`

* Show all packets with summary

    `for e in data: print e.summary()`

* Show all packets with parsed fields

    `for e in data: print repr(e) + '\n'`

* Show all packets with parsed fields

    `for e in range(len(data)): print "Packet",str(e) + ":\n" + repr(data[e]),'\n'`

## Capture Live Data
* Identify KillerBee Dongle using KillerBee functions: 

    `zbdev`<br>
    `NOTE: To identify the device you will need to note one of the colon delimited numbers under the "Dev" header. Example: 1:3`

* Identify KillerBee Dongle using kbutils

    `kbutils.devlist()`<br>
    `kbutils.devlist()[0][0]`<br>
    `NOTE: The second command actually returns a reference to the first dongle in the list of lists which can be passed into functions.`

* Sniff ZigBee packets:

    `data = kbsniff(iface=devlist()[0][0],count=5,channel=25)`

* Get summary of collected packets:

    `data.display()`

* Send one of those packets:

    `kbsendp(data[0],iface=kbutils.devlist()[0][0],channel=24)`<br><br>

* Resend captured packets but only pick those packets with a Network Layer.

    `kb_send = KillerBee(device=kbutils.devlist()[0][0])`<br>
    `kb_send.set_channel(25)`<br>
    `for e in data:`<br>
    `>>>>if e.haslayer(ZigbeeNWK):`<br>
    `>>>>>>>>kbsendp(e,iface=kb_send,inter=1,count=1)`

* Find ZigBee network (attribution: Hacking Exposed Wireless)

    `brpkt = Dot15d4()/Dot15d4Cmd(cmd_id='BeaconReq',dest_addr=0xffff)`<br>
    `kb_send = KillerBee(device=kbutils.devlist()[0][0])`<br>
    `for e in range(11,27):`<br>
    `>>>print "Channel:",e`<br>
    `>>>kb_send.set_channel(e)`<br>
    `>>>dp = kbsrp1(brpkt,iface=kb_send,timeout=1)`<br>
    `>>>if dp: print dp.show()`
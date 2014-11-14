##Setting up for zbscapy
###Setup scapy-com
* Clone and install scapy-com

    hg clone https://bitbucket.org/secdev/scapy-com

* Update for interactive python

    cd scapy-com<br>
    vim scapy/config.py

* Change: interactive_shell = "ipython"

    sudo python setup.py install

* NOTE: You WILL always receive error messages about Scapy's "ls" command. It seems that Scapy uses an "ls" alias but iPython also sets up an "ls" alias. Therefore they clash and iPython's "ls" cannot be used.

### Setup KillerBee
* Checkout and install all killerbee

    svn checkout http://killerbee.googlecode.com/svn killerbee

* Edit the zbscapy file

    cd killerbee/trunk/killerbee/tools<br>
    vim zbscapy 

* Remove IPv6 warning by adding the following line after the "import logger" line

    logging.getLogger("scapy.runtime").setLevel(logging.ERROR)


* Install KillerBee
    
    sudo python setup.py install

##Using zbscapy
* Start zbscapy
* Change into working directory and run zbscapy
* Import file

    inf = 'file.pcap'<br>
    data = kbrdpcap(inf)

* Show one packet

    data[0]<br>
    data[0].summary()

* Show all packets - these are the raw bytes

    for e in data: print e

* Show all packets - this will error because it is not a string, thus we need other ways to print it out

    for e in data: print e.encode('hex')

* Show all packets with summary

    for e in data: print e.summary()

* Show all packets with parsed fields

    for e in data: print repr(e) + '\n'

* Show all packets with parsed fields

    for e in range(len(data)): print "Packet",str(e) + ":\n" + repr(data[e]),'\n'
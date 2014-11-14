##Setting up for zbscapy
###Setup scapy-com
* Clone and install scapy-com

    `hg clone https://bitbucket.org/secdev/scapy-com`

* To leverage ipython functionality update scapy-com for interactive python.

    `cd scapy-com`<br>
    `vim scapy/config.py`<br>
    `Change: interactive_shell = "ipython"`

* Run installation script

    `sudo python setup.py install`

* NOTE: You WILL always receive error messages about Scapy's "ls" command. It seems that Scapy uses an "ls" alias but iPython also sets up an "ls" alias. Therefore they clash and iPython's "ls" cannot be used.

### Setup KillerBee
* Checkout and install all killerbee

    `svn checkout http://killerbee.googlecode.com/svn killerbee`

* Edit the zbscapy file

    `cd killerbee/trunk/killerbee/tools`<br>
    `vim zbscapy `

* Remove IPv6 warning by adding the following line after the "import logger" line

    `logging.getLogger("scapy.runtime").setLevel(logging.ERROR)`


* Run KillerBee installation script
    
    `sudo python setup.py install`
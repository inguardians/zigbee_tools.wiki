##Setting up for zbscapy
###Setup [scapy-com](https://bitbucket.org/secdev/scapy-com)
* Clone and install [scapy-com](https://bitbucket.org/secdev/scapy-com)

```
hg clone https://bitbucket.org/secdev/scapy-com
```

* To leverage ipython functionality update scapy-com for interactive python.

```
cd scapy-com
vim scapy/config.py
```
    * Change: interactive_shell = "ipython"

* Run installation script

```
sudo python setup.py install
```
    * NOTE: You WILL always receive error messages about Scapy's "ls" command. It seems that Scapy uses an "ls" alias but iPython also sets up an "ls" alias. Therefore they clash and iPython's "ls" cannot be used.

### Setup [KillerBee](https://code.google.com/p/killerbee/)
* Checkout and install all [KillerBee](https://code.google.com/p/killerbee/)

```
git checkout https://github.com/riverloopsec/killerbee.git killerbee
```

* Edit the zbscapy file

```
cd killerbee/trunk/killerbee/tools
vim zbscapy 
```

* Remove IPv6 warning by adding the following line after the "import logger" line

```
logging.getLogger("scapy.runtime").setLevel(logging.ERROR)
```

* Run KillerBee installation script

```
sudo python setup.py install
```

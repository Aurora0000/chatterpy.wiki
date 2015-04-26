# Installing ChatterPy
Installing ChatterPy should be relatively painless, especially on *nix operating systems. Windows systems may encounter some issues with OpenSSL and pyOpenSSL, if you do, make sure you use [this version] (https://www.egenix.com/cryptodownload/?file=egenix-pyopenssl-0.13.0_1.0.0g_1.win-amd64-py2.7.msi). 

**You need to use Python 2.7. Python 3 is *not* supported because Twisted hasn't updated!**

## Windows
- Get [Twisted and its dependencies] (http://twistedmatrix.com/trac/wiki/Downloads).
- Use pip to get yapsy, feedparser and beautifulsoup (look below and do the same with the Windows command line; Python 2.7.9+ ships with pip by default)
- Done.

## Linux
### Debian, Ubuntu and derivatives

    sudo apt-get install python-twisted python-pip
    sudo pip install yapsy
    git clone https://github.com/Aurora0000/chatterpy.git
Optionally (for some default plugins):

    sudo pip install feedparser
    sudo pip install beautifulsoup4

### Other distributions
- It's probably easiest to use pip unless your distribution has pre-built packages for twisted etc.
- Just install the following:


    pip install twisted pyOpenSSL yapsy feedparser beautifulsoup4

You may need to use pyOpenSSL 0.12 if the latest version fails. In this case, use:

    pip install pyOpenSSL==0.12

If you have any issues in doing this, feel free to drop into #int0x10 on the [IRC chat] (https://int0x10.com/webchat) and ask for Aurora01, where I'll try and help.
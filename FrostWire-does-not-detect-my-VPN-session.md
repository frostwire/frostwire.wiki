FrostWire on Windows will only detect VPN sessions we've been able to test with users like you.

In Windows FrostWire just looks at the names of the Network Interfaces and if it finds a known VPN provider from [this list](https://github.com/frostwire/frostwire/blob/master/desktop/src/com/limegroup/gnutella/gui/VPNs.java#L84) it turns the VPN Indicator to Green, otherwise, even if you have a VPN session on it will not display it correctly.

***NOTE: As long as your VPN session is on, FrostWire will use it unless you've manually told FrostWire to use some other network interface in the advanced network settings of FrostWire***

If you are using a VPN provider that's not recommended in our [VPN web page](https://www.frostwire.com/vpn) there's a chance FrostWire will not know about it and you can help us fix that today by helping us add it to [the list](https://github.com/frostwire/frostwire/blob/master/desktop/src/com/limegroup/gnutella/gui/VPNs.java#L84).

We'll need you to let us know the name of the Network Interface your VPN provider creates when you start a a VPN session.

So please do the following.

1. Start a VPN session with your VPN app.

## Windows Users

2. Open **cmd.exe**
3. Enter the following command `netstat -ar`

We're interested in the Network Interface name created by your VPN session, in Windows it'll be on this section of netstat's output
```
===========================================================================
Interface List
12...1c 1b 0d 08 e5 ec ......Realtek PCIe GBE Family Controller
 1...........................Software Loopback Interface 1
 2...00 00 00 00 00 00 00 e0 <Name of Your VPN Interface somewhere in here>
 3...0f 00 00 00 00 00 00 e0 Some other Interface
===========================================================================
```

4. Go to our [discord chatroom](https://www.frostwire.com/chat) and talk to one of the developers (usually @gubatron) to let them know the name of the Network Interface that is created when you start a session, also the name of your VPN provider.


## macOS & Linux

Let's talk on discord, this shouldn't be happenin, VPN network interface detection in POSIX operating systems is pretty generic.



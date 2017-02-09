Here is a rough tree of the required calling functions we need to implement for OvsGre. Example entry:
- \<directory\>/\<filename\>
   * \<line-number\> : \<calling-function\> : \<note-on-change\>

***
- 
- ciao-launcher/network.go
   * 60 : `initNetworkPhase1()` : set mode
   * 68 : `initNetworkPhase1()` : `cn.Init()` is called, `cn.Init()`, line 275 in networking/libsnnet/cn.go

- networking/libsnnet/cn.go
   * 292 : `Init()` : add switch statement for OvsGre, currently has an if. We want to support more modes later
   * 430 : `rebuildVnicMap()` : looks like we need some sort of bridge prefix/id. We also need to add support for different types of nodes
   * 987 : `createAndEnableBridge()` : `gre.connect()` calls netlink library, not ovs
      * https://github.com/vishvananda/netlink
   * 990 : `createAndEnableBridge()` : `gre.createBridge(ovs)` also seems to call a netlink library
   * Quick note, `cn.bridgeMap[]` is tracking all current bridges. May be important later

## USB/UART

The USB/UART Interface provides two protocols: A JSON-RPC 2.0 protocol and a binary protocol.

Messages starting with 0x7B "{" or 0x5B "[" are to be interpreted as JSON-RPC messages.

Messages starting with 0xFF must not be interpreted at the moment.

All other messages have to be interpreted as binary messages.


### JSON-RPC 2.0

Protocol version: 0x01 (Prerelease)


#### Methods


```
--> {"jsonrpc": "2.0", "method": "GetMainboardFwVer", "id": n}
<-- {"jsonrpc": "2.0", "result": uint32, "id": n}

--> {"jsonrpc": "2.0", "method": "GetMainboardHwVer", "id": n}
<-- {"jsonrpc": "2.0", "result": uint32, "id": n}

--> {"jsonrpc": "2.0", "method": "GetMainboardID", "id": n}
<-- {"jsonrpc": "2.0", "result": [uint32, uint32, uint32], "id": n}

--> {"jsonrpc": "2.0", "method": "GetMainboardProtoVer", "id": n}
<-- {"jsonrpc": "2.0", "result": uint8, "id": n}

--> {"jsonrpc": "2.0", "method": "ListFeeders", "id": n}
<-- {"jsonrpc": "2.0", "result": [uint8, … ,uint8], "id": n}

--> {"jsonrpc": "2.0", "method": "MainboardReset", "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}

--> {"jsonrpc": "2.0", "method": "ResetMainboardError", "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}

--> {"jsonrpc": "2.0", "method": "ForceMainboardError", "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}

--> {"jsonrpc": "2.0", "method": "GetMainboardStatus", "id": n}
<-- {"jsonrpc": "2.0", "result": uint8, "id": n}

--> {"jsonrpc": "2.0", "method": "GetMainboardError", "id": n}
<-- {"jsonrpc": "2.0", "result": uint8, "id": n}

--> {"jsonrpc": "2.0", "method": "ListAllFeederStatus", "id": n}
<-- {"jsonrpc": "2.0", "result": [uint8, … ,uint8], "id": n}

--> {"jsonrpc": "2.0", "method": "ListAllFeederError", "id": n}
<-- {"jsonrpc": "2.0", "result": [uint8, … ,uint8], "id": n}

--> {"jsonrpc": "2.0", "method": "RunMainboardSelfTest", "id": n}
<-- {"jsonrpc": "2.0", "result": uint8, "id": n}
```





```
--> {"jsonrpc": "2.0", "method": "GetFeederFwVer", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": uint32, "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederHwVer", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": uint32, "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederID", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": [uint32, uint32, uint32], "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederProtoVer", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": uint8, "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederStatus", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": uint8, "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederError", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": uint8, "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederTotalFeeds", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": uint64, "id": n}

--> {"jsonrpc": "2.0", "method": "FeedFeeder", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}

--> {"jsonrpc": "2.0", "method": "ResetFeederError", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": uint8, "id": n}

--> {"jsonrpc": "2.0", "method": "ForceFeederError", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": uint8, "id": n}

--> {"jsonrpc": "2.0", "method": "FeederReset", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederPartPitch", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": uint8, "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederFeedSpeed", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": uint8, "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederDispBright", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": uint8, "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederMotDir", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": uint8, "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederRemParts", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": int32, "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederTotParts", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": int32, "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederLowWarn", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": uint16, "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederMotSlowDelay", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": uint16, "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederShortID", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": String, "id": n}

--> {"jsonrpc": "2.0", "method": "GetFeederLongID", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": String, "id": n}

--> {"jsonrpc": "2.0", "method": "SetFeederPartPitch", "params": {"feederSlot": uint8, "pitch": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}

--> {"jsonrpc": "2.0", "method": "SetFeederFeedSpeed", "params": {"feederSlot": uint8, "speed": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}

--> {"jsonrpc": "2.0", "method": "SetFeederDispBright", "params": {"feederSlot": uint8, "bright": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}

--> {"jsonrpc": "2.0", "method": "SetFeederMotDir", "params": {"feederSlot": uint8, "dir": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}

--> {"jsonrpc": "2.0", "method": "SetFeederRemParts", "params": {"feederSlot": uint8, "remaining": int32}, "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}

--> {"jsonrpc": "2.0", "method": "SetFeederTotParts", "params": {"feederSlot": uint8, "total": int32}, "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}

--> {"jsonrpc": "2.0", "method": "SetFeederLowWarn", "params": {"feederSlot": uint8, "warn": uint16}, "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}

--> {"jsonrpc": "2.0", "method": "SetFeederMotSlowDelay", "params": {"feederSlot": uint8, "delay": uint16}, "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}

--> {"jsonrpc": "2.0", "method": "SetFeederShortID", "params": {"feederSlot": uint8, "shortID": String}, "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}

--> {"jsonrpc": "2.0", "method": "SetFeederLongID", "params": {"feederSlot": uint8, "longID": String}, "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}

--> {"jsonrpc": "2.0", "method": "RunFeederSelf", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "result": 0, "id": n}
```



#### Errors

If an error occurred during the execution of a request the motherboard must reply with an error. If applicable the error shall be one of the JSON-RPC 2.0 pre-defined errors.


```
--> {"jsonrpc": "2.0", "method": "NotExisting", "id": n}
<-- {"jsonrpc": "2.0", "error": {"code": -32601, "message": "Method not found"}, "id": n}
```


Application specific error codes are defined in the [Feeder Mainboard Interface Specification](https://github.com/SG-O/MiniFeed/wiki/Feeder---Mainboard-Interface).


```
--> {"jsonrpc": "2.0", "method": "FeedFeeder", "params": {"feederSlot": uint8}, "id": n}
<-- {"jsonrpc": "2.0", "error": {"code": 4, "message": "Out of components"}, "id": n}

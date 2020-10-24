# Limit
- iblessing version >= 0.4.4

# Objc Call Snapshots
The objc-msg-xref scanner will produce a call snapshots in json format, it records all parameter snapshots before calling objc_msgSend:

```json
{
	"snapshots": [{
		"id": 66,
		"cls": "IBSRoot",
		"clsa": 4295024352,
		"m": "-[IBSRoot rootInstanceMethodWithPrimaryBOOL:primaryInt:primaryFloat:primaryDouble:]",
		"ma": 4295000772,
		"calls": [
			[{
				"e": "B",
				"t": "bool",
				"v": "0x1",
				"r": true,
				"p": true
			}, {
				"e": "i",
				"t": "int",
				"v": "0xaaaa",
				"r": true,
				"p": true
			}, {
				"e": "f",
				"t": "float",
				"v": "0x1",
				"r": false,
				"p": true
			}, {
				"e": "d",
				"t": "double",
				"v": "0x0",
				"r": false,
				"p": true
			}]
		]
	}, {
		"id": 67,
		"cls": "IBSRoot",
		"clsa": 4295024352,
		"m": "-[IBSRoot rootInstanceMethodWithCTypesPrimaryStruct:primaryStructPtr:rawPtrVal:constCString:dynamicCString:]",
		"ma": 4295000808,
		"calls": [
			[{
				"e": "{PrimaryStruct=ii*}",
				"t": "",
				"v": "0xbbbb0000aaaa",
				"r": false,
				"p": false
			}, {
				"e": "^{PrimaryStruct=ii*}",
				"t": "",
				"v": "0x10000bda8",
				"r": false,
				"p": false
			}, {
				"e": "^v",
				"t": "",
				"v": "0x2ffffff50",
				"r": false,
				"p": false
			}, {
				"e": "*",
				"t": "char *",
				"v": "0x1024",
				"r": false,
				"p": false
			}]
		]
	}, {
		"id": 70,
		"cls": "IBSRoot",
		"clsa": 4295024352,
		"m": "-[IBSRoot rootInstanceMethodWithOCObjectConstOCStringVal:constOCDictVal:dynamicOCStringVal:dynamicOCDict:selfInput:localAllocate:]",
		"ma": 4295000436,
		"calls": [
			[{
				"e": "id",
				"t": "NSString",
				"v": "const oc string",
				"r": true,
				"p": false
			}, {
				"e": "id",
				"t": "",
				"v": "0x10000de20",
				"r": false,
				"p": false
			}, {
				"e": "id",
				"t": "NSString",
				"v": "dynamic string",
				"r": true,
				"p": false
			}, {
				"e": "id",
				"t": "",
				"v": "0x10000de20",
				"r": false,
				"p": false
			}, {
				"e": "id",
				"t": "IBSCallTester",
				"v": "",
				"r": false,
				"p": false
			}, {
				"e": "id",
				"t": "InstanceObject",
				"v": "",
				"r": false,
				"p": false
			}]
		]
	}],
	"version": "0.1"
}
```
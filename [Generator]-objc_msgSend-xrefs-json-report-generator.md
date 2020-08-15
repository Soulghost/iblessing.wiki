# Introduction
Convert an iblessing objc_msgSend xrefs report to json format.

# Version
[iblessing 0.2.2.1](https://github.com/Soulghost/iblessing/releases/tag/beta-0.2.2.1) and above.

# Usage
First, you need to generate a report with the [objc-msg-xref scanner](https://github.com/Soulghost/iblessing#scan-for-all-objc_msgsend-xrefs), then feed the report to objc-msg-xref-json generator to generate a json format report.
```
iblessing -m generator -i objc-msg-xref-json -f <path-to-iblessing-objc-msg-xref-scanner-report>
```

# Preview
## Raw Report
```
iblessing methodchains,ver:0.2;
chainId,sel,prefix,className,methodName,prevMethods,nextMethods
38,0x1000064d4,+[AppDelegate class],+,AppDelegate,class,[37#0x1000063e8],[]
2,0x0,+[BlockSubA new],+,BlockSubA,new,[1#0x100005dbc@10#0x100005d30],[]
...
```

## Convert to JSON
```js
{
	"version": "0.2",
	"methods": [{
		"id": 1,
		"sel": "-[IBSCallTester testLocalBlockOnStack]",
		"imp": "0x100005d8c",
		"preMethods": [],
		"postMethods": [{
			"id": 2,
			"addr": "0x100005dbc"
		}, {
			"id": 10,
			"addr": "0x100005e4c"
		}]
	}, {
		"id": 2,
		"sel": "+[BlockSubA new]",
		"imp": "0x0",
		"preMethods": [{
			"id": 1,
			"addr": "0x100005dbc"
		}, {
			"id": 10,
			"addr": "0x100005d30"
		}],
		"postMethods": []
	}, /** ... */]
}
```

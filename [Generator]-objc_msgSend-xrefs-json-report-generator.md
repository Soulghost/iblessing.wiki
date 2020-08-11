# Introduction
Convert an iblessing objc_msgSend xrefs report to json format.

# Version
[iblessing 0.2.2](https://github.com/Soulghost/iblessing/releases/tag/beta-0.2.2) and above.

# Usage
First, you need to generate a report with the [objc-msg-xref scanner](https://github.com/Soulghost/iblessing#scan-for-all-objc_msgsend-xrefs), then feed the report to objc-msg-xref-json generator to generate a json format report.
```
iblessing -m generator -i objc-msg-xref-json -f <path-to-iblessing-objc-msg-xref-scanner-report>
```

# Preview
## Raw Report
```
$ head /Users/soulghost/Desktop/git/iblessing-public/iblessing/build/Debug/iblessing-sample_method-xrefs.iblessing.txt
iblessing methodchains,ver:0.2;
chainId,sel,prefix,className,methodName,prevMethods,nextMethods
36,0x0,+[AppDelegate class],+,AppDelegate,class,[35#0x1000063e8],[]
5,0x0,+[BlockSubA new],+,BlockSubA,new,[12#0x100005d30@4#0x100005dbc],[]
11,0x10000572c,+[IBSCallTester testInstanceCallToRootClassMethodAncestor],+,IBSCallTester,testInstanceCallToRootClassMethodAncestor,[],[13#0x10000577c@14#0x10000578c@9#0x100005760]
18,0x1000056ac,+[IBSCallTester testPrimaryCallToRootClassMethodAncestor],+,IBSCallTester,testPrimaryCallToRootClassMethodAncestor,[],[19#0x1000056dc]
2,0x1000056ec,+[IBSCallTester testReflectionCallToRootClassMethodAncestor],+,IBSCallTester,testReflectionCallToRootClassMethodAncestor,[],[3#0x10000571c]
14,0x10000565c,+[IBSRoot rootClassMethodCallFromInstanceClass],+,IBSRoot,rootClassMethodCallFromInstanceClass,[11#0x10000578c],[]
19,0x100005634,+[IBSRoot rootClassMethodCallFromPrimary],+,IBSRoot,rootClassMethodCallFromPrimary,[18#0x1000056dc],[]
3,0x100005648,+[IBSRoot rootClassMethodCallFromReflection],+,IBSRoot,rootClassMethodCallFromReflection,[2#0x10000571c],[]
```

## Convert to JSON
```js
{
	"version": "0.2",
	"methods": [{
		"id": 1,
		"sel": "-[IBSCallTester testLoop]",
		"preMethods": [{
			"id": 1,
			"callerAddr": "0x100005bf0"
		}],
		"postMethods": [{
			"id": 1,
			"callerAddr": "0x100005bf0"
		}]
	}, {
		"id": 2,
		"sel": "+[IBSCallTester testReflectionCallToRootClassMethodAncestor]",
		"preMethods": [],
		"postMethods": [{
			"id": 3,
			"callerAddr": "0x10000571c"
		}]
	} /**...*/]
}
```

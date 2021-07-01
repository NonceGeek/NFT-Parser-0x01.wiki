# 合约管理人地址

> 0xf24FF3a9CF04c71Dbc94D0b566f7A27B94566cac

> Priv: 5fb92d6e98884f76de468fa3f6278f8807c48bebc13595d45af5bdc4da702133
# 相关合约基础使用

## ERC721合约

### 合约地址

> 0x962c0940d72E7Db6c9a5F81f1cA87D8DB2B82A23

### 合约ABI

[ERC721Abi](https://www.wolai.com/u7Kbbhmiv3mLpcSnhM6YAA)

### 相关方法解析

1. balanceOf(address)

> 参数：用户地址  返回值：地址为address的用户所有拥有的NFT数量

2. tokenOfOwnerByIndex(address,index)

> 参数1：address类型（用户地址），参数2：uint类型（0-用户所拥有的的NFT数量-1）   返回值：根据索引值index返回地址为address的用户的tokenID

3. tokenURI(uint)

> 参数：uint类型   返回值：根据tokenID找到对应的NFT资源URI 

## EvidenceFactory合约

### 合约地址

0xB942FA2273C7Bce69833e891BDdFd7212d2dA415

### 合约ABI

```
[
	{
		"constant": true,
		"inputs": [
			{
				"name": "key",
				"type": "string"
			}
		],
		"name": "getEvidenceByKey",
		"outputs": [
			{
				"name": "",
				"type": "string"
			},
			{
				"name": "",
				"type": "address[]"
			},
			{
				"name": "",
				"type": "address[]"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": false,
		"inputs": [
			{
				"name": "addr",
				"type": "address"
			}
		],
		"name": "addSignatures",
		"outputs": [
			{
				"name": "",
				"type": "bool"
			}
		],
		"payable": false,
		"stateMutability": "nonpayable",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [
			{
				"name": "index",
				"type": "uint256"
			}
		],
		"name": "getSigner",
		"outputs": [
			{
				"name": "",
				"type": "address"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [
			{
				"name": "addr",
				"type": "address"
			}
		],
		"name": "getEvidence",
		"outputs": [
			{
				"name": "",
				"type": "string"
			},
			{
				"name": "",
				"type": "address[]"
			},
			{
				"name": "",
				"type": "address[]"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [
			{
				"name": "addr",
				"type": "address"
			}
		],
		"name": "verify",
		"outputs": [
			{
				"name": "",
				"type": "bool"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [],
		"name": "getSigners",
		"outputs": [
			{
				"name": "",
				"type": "address[]"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"constant": false,
		"inputs": [
			{
				"name": "evi",
				"type": "string"
			}
		],
		"name": "newEvidence",
		"outputs": [
			{
				"name": "",
				"type": "address"
			}
		],
		"payable": false,
		"stateMutability": "nonpayable",
		"type": "function"
	},
	{
		"constant": false,
		"inputs": [
			{
				"name": "key",
				"type": "string"
			},
			{
				"name": "evi",
				"type": "string"
			}
		],
		"name": "newEvidenceByKey",
		"outputs": [
			{
				"name": "",
				"type": "address"
			}
		],
		"payable": false,
		"stateMutability": "nonpayable",
		"type": "function"
	},
	{
		"constant": true,
		"inputs": [],
		"name": "getSignersSize",
		"outputs": [
			{
				"name": "",
				"type": "uint256"
			}
		],
		"payable": false,
		"stateMutability": "view",
		"type": "function"
	},
	{
		"inputs": [
			{
				"name": "evidenceSigners",
				"type": "address[]"
			}
		],
		"payable": false,
		"stateMutability": "nonpayable",
		"type": "constructor"
	},
	{
		"anonymous": false,
		"inputs": [
			{
				"indexed": false,
				"name": "addr",
				"type": "address"
			}
		],
		"name": "newEvidenceEvent",
		"type": "event"
	},
	{
		"anonymous": false,
		"inputs": [
			{
				"indexed": false,
				"name": "addr",
				"type": "address"
			},
			{
				"indexed": false,
				"name": "key",
				"type": "string"
			}
		],
		"name": "newEvidenceEventWithKey",
		"type": "event"
	}
]
```

### 相关方法调用

1. getEvidenceByKey(string)

> 参数:string类型（链ID:ERC721合约地址:TokenID）  返回值：evidence存证信息

# Web3.js与合约交互

## 创建Web3实例

```js
const Web3 = require('web3');
const urlRPC = 'https://elixir.leeduckgo.com';
const web3 = new Web3(urlRPC);
```

## 初始化ERC721合约

```js
const address = '0xf24FF3a9CF04c71Dbc94D0b566f7A27B94566cac';  
const erc721Abi = [...];  
const erc721Address = '0x962c0940d72E7Db6c9a5F81f1cA87D8DB2B82A23';  
const erc721Contract = new web3.eth.Contract(erc721Abi, erc721Address); // 初始化合约
```

## 初始化EvidenceFactory合约

```js
const evidenceFactoryAddress = '0xB942FA2273C7Bce69833e891BDdFd7212d2dA415';  
const evidenceAbi = [...];  
const evidenceContract = new web3.eth.Contract(evidenceAbi, evidenceFactoryAddress);
```

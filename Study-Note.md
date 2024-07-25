# BTC密码学原理
1. Hash
2. 签名
## Hash
### hash函数的性质
1. collision resistance(哈希碰撞)
2. hading(单向的)
3. Puzzle friendly

### 比特币挖矿
1. 区块的header上有一个区域存nonce（随机数），将整个header取hash,得到的值落在指定target内，不断尝试的过程，就是挖矿
2. difficult to solve, but easy to verify.
3. 比特币中用的hash函数是SHA-256(Secure Hash Algorithm)

## 签名
1. 开户：在本地创建公私钥对
2. 非对称加密
3. BTC交易中，签名用的是发起人私钥，验证签名用的这个人的公钥
4. 生成公私钥要有一个好的随机源（a good source of randomness）

# BTC中的数据结构
1. Hash pointers(不仅保留结构体起始位置，也要保存结构体的hash值)
2. 区块链：一个一个区块组成的链表
3. 区块链和普通链表的区别：Hash指针取代了普通指针
4. tamper-evident log
5. Merkle tree
6. block header;block body
7. proof of membership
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
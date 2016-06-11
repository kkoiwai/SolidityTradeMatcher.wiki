# SolidityTradeMatcher wiki


## Issues

* なぜか自動でminerが走らない（気がする
 * `$ docker exec -it ethereum1 bash` でコンソールを起動
 * `# geth attach ipc:/home/ethereum/testnet5101/data/geth.ipc` でgeth consoleを立ち上げ
 * `> miner.start()` でマイニング開始
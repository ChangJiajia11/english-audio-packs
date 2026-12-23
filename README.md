# english-audio-packs

英语分级阅读录音包下载源。启蒙+小学：英文 5378 条 / 中文 5229 条，标准化版。

bin 以 base64 分片存放（每片 8MiB 二进制），按 manifest.json 顺序下载、解码、拼接，校验 SHA256。

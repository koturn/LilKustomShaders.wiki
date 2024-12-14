開発上のメモ
============

## templateブランチのzipファイル化

`*.meta` ファイルは除外してzipファイルにする．
ついでにディレクトリエントリも除外しておく．

```
$ zip -9 -j -x '*.meta' -r /tmp/TemplateAll.zip TemplateAll/
```

## その他

Include Resolverで生成されるファイルはなるべくNTFSでMFTに格納されるような小さいファイルサイズにしておきたい（512 Bytes ?）．
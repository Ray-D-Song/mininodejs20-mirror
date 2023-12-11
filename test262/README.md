## test262

参考 [test262-harness](https://github.com/bterlson/test262-harness)

安装依赖(这里以 yarn 为例, 也可以使用 npm)
```bash
yarn
```

执行全部测试
```bash
yarn testall
```
或者自定义
```bash
yarn test --threads n --hostType node --hostPath path/to/nodeall.exe path/to/test.js
```

具体选项如输出报告等参考命令行选项

```bash
yarn test --help
```



## node 测试

node 原有的测试中, 删除了以下内容

* addons：原生插件相关
* cctest：C++ 接口相关
* doctool：文档生成
* es-module：暂时不支持 import 和 export
* fuzzers：模糊测试
* js-native-api：n-api相关
* message：由于目前报错信息等差别很大，暂时删除
* node-api：n-api相关
* overlapped-checker：异步IO，但是是C++测试，暂时删除
* pseudo-tty：伪终端测试，删除
* v8-updates：v8性能相关
* wasi：WebAssembly 相关

另外, 会自动跳过所有的 `.mjs` 

执行全部测试
```bash
python tools/test.py
```
或者
```bash
python tools/test.py abort
```
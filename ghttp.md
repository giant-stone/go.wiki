# ghttp 包

设计之初对内置 net/http 包简单封装，为了支持**链式调用**([Method Chaining](https://en.wikipedia.org/wiki/Method_chaining))和设置 HTTP 连接超时简单，后续加上 [golang/mock](https://github.com/golang/mock) 支持。

mock 示例见 https://github.com/giant-stone/go/blob/master/ghttp/ghttp_test.go#L15

TODO：补充同类库用法和性能对比。
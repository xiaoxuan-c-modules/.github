# XiaoXuan C Modules Default Registry

The default registry for _XiaoXuan C_, provides the basic and essential C modules, such as the standard library, HTTP client, ASON parser, etc. for _XiaoXuan C_ development.

## Usage

You can use the modules in this registry without module path prefix. For example, to run the `hello-world` program, you can write:

```sh
anc run hello-world
```

It is equivalent to:

```sh
anc run github.com/xiaoxuan-c-modules/hello-world
```

Similarly, to add a dependency on the `http-client` module in your project, you can simply add it to your `ancc.ason` file without specifying the full module path:

```ason
dependencies: [
    "http-client@1.0.0"
]
```

It is equivalent to:

```ason
dependencies: [
    "github.com/xiaoxuan-c-modules/http-client@1.0.0"
]
```

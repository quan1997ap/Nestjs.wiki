##  Setting debug Nodejs

**1. Chọn trình debug ( Node js )**
![image](https://github.com/quan1997ap/Nestjs/assets/38683698/1b56c4b6-7c5e-4703-a752-a9bc01851365)

**2. Config file _launch.json_**

https://dev.to/gentax/nestjs-right-settings-for-debugging-kl0#:~:text=open%20to%20VSCode%20settings%2C%20then,select%20Always%20from%20the%20dropdown.&text=It%20enables%20debug%20and%20console.

```
{
    "version": "0.2.0",
    "configurations": [
      {
        "type": "node",
        "request": "launch",
        "name": "Debug Nest Framework",
        "runtimeExecutable": "npm",
        "runtimeArgs": [
          "run",
          "start:debug",
          "--",
          "--inspect-brk"
        ],
        "autoAttachChildProcesses": true,
        "restart": true,
        "sourceMaps": true,
        "stopOnEntry": false,
        "console": "integratedTerminal",
      }
    ]
}
```


Chú ý: Sửa file **package.json** để vừa **debug** vừa **hot-reload**
```
    "start:dev": "nest build --webpack --webpackPath webpack-hmr.config.js --watch",
    "start:debug": "nest build --webpack --webpackPath webpack-hmr.config.js --debug --watch",
```
**3. Đặt debugger**

![image](https://github.com/quan1997ap/Nestjs/assets/38683698/2b56366f-9f81-4b53-aa4b-eb4e63022a1a)



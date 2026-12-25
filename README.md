# ShellLab | Linux / Shell 工程实训

在浏览器中完成 8 章、24 个 Linux/Shell 实战练习，面向系统测试、自动驾驶仿真和台架测试初学者。

## Online demo / 在线练习

[GitHub Pages](https://shaoxiangm.github.io/ShellLab/) · No installation required.

## Run locally / 本地运行

直接打开 `index.html`，或者运行：

```bash
python -m http.server 8080
```

访问 http://localhost:8080。不需要额外依赖、虚拟机或登录。

## Features

- 浏览器内的交互式终端、虚拟文件系统、命令历史和简易自动补全
- 文件管理、权限、进程、日志、脚本、网络、环境变量、综合工程实训
- 任务状态验证、提示和答案、进度本地保存
- 响应式布局，浅色/深色模式

## Simulation limits

ShellLab is a **teaching simulator**, not a real Linux kernel or complete Bash shell. It supports a constrained command subset, with simulated networking and process data. No commands execute on the user's host, and no network requests are made by simulated commands. Real Bash quoting, flags, regex, file permissions and scripts have more comprehensive behavior. Use WSL 2 + Ubuntu or real Linux for actual deployment and later-stage practice.

## License

MIT — see the license notice in index.html. Contributions welcome.

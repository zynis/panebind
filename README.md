# PaneBind

PaneBind 是 Windows 11 窗口增强工具，提供移动磁吸、Ctrl 联动、停靠和可编辑的快捷键。界面操作见[中文快速入门](docs/V1_QUICK_START.md)。V1 仍为 PARTIAL，真人 UAT 为 PENDING。完整功能要求见 [V1 开发指引](docs/PANEBIND_V1_DEVELOPMENT_GUIDE.md)。

## 构建与验证

需要现有的 CMake 3.25 或更新版本、C++20 编译器以及 Windows SDK。默认只构建一个产品程序。在 Windows 开发命令行执行：

```powershell
cmake -S . -B out/current
cmake --build out/current --config Release
```

使用 Visual Studio 生成器时，程序位于 `out/current/src/platform/windows/Release/panebind.exe`。默认配置位于当前用户的 `%LOCALAPPDATA%\PaneBind\settings.ini`。

使用同一构建目录，按改动选择已有离线检查。例如验证设置编辑：

```powershell
cmake -S . -B out/current -DBUILD_TESTING=ON
cmake --build out/current --config Release --target panebind-v1-settings-editor-tests
ctest --test-dir out/current -C Release -R '^v1-settings-editor$' --output-on-failure
```

只有确需验证实际窗口行为时，才使用已授权的隔离会话和本次构建。只准备本次所需文件，结束后删除临时产物和部署副本。旧实验代码、批量测试环境及报告已移出当前工作树，历史版本可用提交 `49e18385d4786fa9262d1b1d0150fca693bd1579` 查阅。

[MIT 许可证](LICENSE)

# Doublemine/homebrew-tap

`rail` 的 Homebrew tap，支持 Linux 和 macOS。安装包放在本仓库的 Releases 里，下载不用登录 GitHub。

## 安装

```sh
brew tap doublemine/tap
brew trust doublemine/tap        # Homebrew 7 第一次用第三方 tap 时要确认信任
brew install doublemine/tap/rail
```

装好以后：

- 服务端运行：

```sh
rail setup
rex config reload
```

- 只当客户端的 Mac 运行（把快捷键和命令面板写进 Mac 本机的 `init.lua`，写完在 Rex 里重新加载配置）：

```sh
rail setup --client --write
```

## 升级

```sh
brew upgrade rail
rail daemon --replace
```

## 卸载

```sh
rail uninstall
brew uninstall rail
```

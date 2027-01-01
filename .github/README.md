# Homebrew tap: WeChat anti-recall for macOS

**English** · [中文说明](../README.md) · [More details](../README_EN.md)

Two Homebrew packages that keep recalled messages in WeChat 4.x on your Mac.

```bash
# app with one button
brew install --cask zengtianli/tap/wechat-unrevoke

# command line
brew install zengtianli/tap/wechattweak
```

<p align="center"><a href="https://github.com/zengtianli/WeChatUnrevoke"><img src="https://raw.githubusercontent.com/zengtianli/WeChatUnrevoke/main/docs/media/demo-en.gif" width="800" alt="WeChatUnrevoke: check the WeChat build, enable anti-recall, protection active"></a></p>

| Package | What it is | Source |
|---|---|---|
| `wechat-unrevoke` | The app | [WeChatUnrevoke](https://github.com/zengtianli/WeChatUnrevoke) |
| `wechattweak` | The command line engine | [WeChatTweak](https://github.com/zengtianli/WeChatTweak) |
| `mirror-displays` | Turn display mirroring on and off, built from source | [fcanas/mirror-displays](https://github.com/fcanas/mirror-displays) |

The app is not notarized by Apple. If macOS blocks it, run this once:

```bash
xattr -dr com.apple.quarantine /Applications/WeChatUnrevoke.app
```

If you have a `wechattweak` from another tap, uninstall it first: `brew uninstall wechattweak`.

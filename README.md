# 原神画面识别资源

`aigameassistant-gi-vision` 是原神插件依赖的 npm 数据包。包入口为 [manifest.json](manifest.json)，记录兼容的 DINOv3 权重摘要、特征版本和分类器列表。当前版本的列表为空，平台可以使用玩家自己标注的样本进行训练。

## 安装

在本目录执行 `npm pack` 生成资源包。将两个压缩包放到平台目录后执行以下命令，版本号按实际文件调整。

```sh
npm install ./aigameassistant-gi-vision-0.1.0.tgz ./aigameassistant-gi-0.1.0.tgz
```

只需将 `aigameassistant-gi` 加到平台插件清单。该资源包没有可执行入口。DINOv3 预训练权重由平台提供，玩家截图、特征缓存和本地训练数据库由平台单独保存。

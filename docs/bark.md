# 配置 Bark 手机通知

用 iPhone 接收神绊MAA 的任务结束通知。以下步骤适用于使用 Bark 官方服务器 `api.day.app` 的配置。

## 安装并取得推送地址

1. 在 iPhone 安装「Bark - 给你的手机发推送」，首次打开时选择「允许」通知。 [App Store 中国区](https://apps.apple.com/cn/app/id1403753865)
2. 在 Bark 中选择官方服务器，复制一条以 `https://api.day.app/` 开头的测试地址。形如 `https://api.day.app/你的DeviceKey/测试通知`，域名后的第一段就是 Device Key。如果手机上复制的是一整条 `curl` 命令，取其中的 HTTPS 地址或 Device Key。 [Bark 官方使用说明](https://github.com/Finb/Bark/blob/master/docs/tutorial.md)

## 在神绊MAA中测试并启用

1. 打开电脑上的「设置 → Bark 推送」，粘贴 Device Key 或完整的官方 HTTPS 推送地址。助手会从地址中提取 Key。
2. 点击「发送测试」。iPhone 收到「神绊MAA 通知测试」后，勾选「任务自动结束或异常时发送手机通知」，再点「保存推送设置」。
3. 保存后 Key 输入框会清空。以后留空可沿用已保存的 Key，或填入新 Key 后重新保存。

通知包含任务模式、成功次数、用时和简要的结束原因。手动点「停止任务」或关闭窗口时保持静默。

## 收不到通知时

| 现象 | 怎么检查 |
| --- | --- |
| 提示 Key 无效、请求被拒绝或设备注册失效 | 在收通知的 iPhone 上打开 Bark，从官方服务器重新复制当前地址或 Key。填入助手后发送测试，再保存。 |
| 提示超时、DNS 解析失败或连接中断 | 等待助手完成重试，可在「日志」查看默认网络或直连的结果。若都失败，检查 Windows 网络是否能访问 `api.day.app`。 |
| 显示「Bark 已接受推送」，iPhone 没有弹出 | 先看 iPhone 的通知中心，再检查「设置 → 通知 → Bark」是否允许通知，以及专注模式、定时推送摘要和手机网络。 |
| 测试能收到，任务结束没收到 | 确认开关已勾选并保存，再查看「日志」里的任务结束原因和 Bark 发送记录。手动停止时没有任务通知。 |

临时网络故障最多重试三次。服务端限流时，按助手的等待提示操作。若收到接受提示，最终送达以手机收件为准。 [Bark 官方常见问题](https://bark.day.app/#/faq) · [Apple 通知设置说明](https://support.apple.com/zh-cn/guide/iphone/-iph7c3d96bab/ios)

## 保护你的 Key

Device Key 和包含它的推送地址都应保密。分享截图前遮住它们。怀疑泄露时，在 Bark 更换 Key，并在助手里重新测试和保存。需要排障时，分享「日志 → 导出诊断包」生成的 ZIP，并附上测试时间和现象。 [隐私说明](privacy.md)

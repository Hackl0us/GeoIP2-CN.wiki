** 文档待更新和补充**

## ClashX / ClashX Pro (macOS)

工具开发者 [@yicheng](https://github.com/yichengchen/clashX) 表示后续会考虑支持自定义 GeoIP 库，目前需要使用手动替换的方式来使用项目中提供的数据库。

配置方式：点击状态栏的 ClashX 图标，选择「配置」> 「选择打开本地配置文件夹」，用本项目提供的 `Country.mmdb` 数据库替换弹出窗口中的同名文件 > 重新启动工具

⚠️ 请勿使用 「配置」> 「实验性功能」> 「更新 IP 数据库」这一功能，否则 IP 数据库会被还原回 MaxMind 的数据库。

## Clash for Windows

工具开发者 [Fndroid](https://github.com/Fndroid/clash_for_windows_pkg) 暂未在工具提供内提供可以自定义 GeoIP 数据库的方式，目前需要使用手动替换的方式来使用项目中提供的数据库。

配置方式：打开软件控制面板 > General 选项卡 > 点击 Home Directory 区域下方的 「Open Directory」 > 用本项目提供的 `Country.mmdb` 数据库替换弹出窗口中的同名文件 > 重新启动工具

## OpenClash (OpenWRT)

工具开发者 [@vernesong](https://github.com/vernesong/OpenClash) 已经积极跟进，在 `v0.40.17` 版本中已经添加了自定义 GEOIP 和自定义大陆 IP 段的功能，并将本项目提供的数据库作为选项提供，非常友好。

配置方式：打开 OpenClash 配置页面 > 全局设置 > GEOIP 数据库订阅 >  下拉菜单中选择本项目 > 保存并应用。另外可以根据个人偏好，设定数据库更新时间间隔（本项目每 3 天更新一次）。

## Clash for Android
工具现已支持侧载 GeoIP2 数据库

## Stash (iOS)
1. 运行 Stash，在下方标签栏中点击 "Settings" 标签，在菜单列表中选择 "More Settings"
2. 页面中找到 "GEOIP DATABASE" 区域，在 "URL" 处粘贴项目提供的 Country.mmdb 下载链接
4. 建议开启 "Auto Update" 功能以保持地址库信息最新
5. 点击 "Update Now" 即可 
![](https://cdn.jsdelivr.net/gh/Hackl0us/image-host/img/2022-03-28_goeip2/geoip2_stash_ios.PNG)

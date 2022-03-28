## Surge 通用配置文件修改
通过修改配置文件可直接配置 GeoIP2 自定义下载地址。

打开 Surge 配置文件，找到 `General` 字段，直接插入以下配置并替换 URL，保存即可。

```text
geoip-maxmind-url = https://geoip2_download_url
```
![](https://cdn.jsdelivr.net/gh/Hackl0us/image-host/img/2022-03-28_goeip2/geoip2_surge_config.jpg)

## Surge for macOS 图形化配置
1. 打开 Surge 的主窗口 (Show Main Windows)
2. 在弹出窗口中，左侧边栏菜单中选择 More > Settings 
3. 在弹出的窗口中的最下方 "GeoIP Database" 区域粘贴项目提供的 `Country.mmdb` 下载链接 
4. 建议勾选 "Automatically updates GeoIP database weekly" 以保持地址库信息最新
5. 点击 "Update Now" 即可
![](https://cdn.jsdelivr.net/gh/Hackl0us/image-host/img/2022-03-28_goeip2/geoip2-surge-mac.png)

## Surge for iOS / iPadOS 图形化配置
1. 运行 Surge，在下方标签栏中点击 "Home" 标签，拉至最下点击 "More Settings"
2. 在弹出的窗口中选择 "GeoIP Database"
3. 在 "CUSTOM GEOIP DATABASE URL" 区域粘贴项目提供的 `Country.mmdb` 下载链接
4. 建议开启 "Automatic Updates"功能以保持地址库信息最新
5. 点击 "Update Now" 即可
![](https://cdn.jsdelivr.net/gh/Hackl0us/image-host/img/2022-03-28_goeip2/geoip2_surge_ios.PNG)

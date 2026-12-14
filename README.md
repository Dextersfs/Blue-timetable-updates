# Blue课表 更新源

Blue Timetable — a clean, fast class schedule app for Chinese students, with academic-system, file, photo and calendar import. Official update manifest and APK releases.

Blue课表(安卓原生课程表)软件内推送更新的公开更新源,仓库 Dextersfs/Blue-timetable-updates(公开,大写 B)。

## 清单

- `update.json`:双通道更新清单。合作版(com.milkfrog.timetable.coop,签名「吴同学与奶蛙合作版」)与主线版(com.milkfrog.timetable,原签名)是两个软件,各认各的通道,绝不串包。
- 清单由 Blue课表技术自研空间按真实出包记录自动生成并发布:包名、versionCode、versionName、包大小、SHA-256、签名证书指纹、更新说明、APK 下载地址。半个月自动推送一次,也可手动推送。
- 合作版只推送过新门禁复审(实验预注册、双评审、虚拟空间结构化证据、仿用户深测)可推荐安装的代;未达门禁的代不进清单。

## 安全:安装前四校验

软件下载 APK 后、拉起安装前必须四项全过,任一不过拒绝安装并删残包:

1. 包名等于本软件(双通道隔离,串包拒绝);
2. versionCode 严格大于已装版本(拒绝降级);
3. APK 的 SHA-256 与本清单一致(防篡改、防下错包);
4. APK 签名证书指纹与清单 certSha256 及已装版本一致(签名校验,防冒充包)。

每次安装走安卓系统确认,不静默偷装;首次更新需用户在系统设置授权「安装未知应用」,只为本软件自更新,不安装其他应用。

## 隐私

- 不收集账号密码:教务系统导入在软件内打开学校教务网页,账号密码只填在学校页面里,本软件不保存、不上传。
- 导入数据只存本机:课表、日程与导入结果保存在手机本地,不上云;检查更新的请求只带当前版本号与通道,不带课表、账号与设备标识。
- 反馈诊断包只含版本号、所选学校、导入跳过条数与解析诊断,不含账号密码与课表内容,且由用户确认后才发送。

## APK 托管状态

- APK 本体托管地址见清单 apkUrl;apkHosting=hosted 时软件才下载,apkHosting=pending 表示 APK 还没有稳定公开托管,软件只提示不下载,绝不拿临时链接充数。
- 主线版 1.8.8.9 APK 已发布在本仓库 Releases 附件,清单 apkUrl 为附件直链、apkHosting=hosted;公开核对大小与 SHA-256 一致后软件才下载。
- 合作版当前没有可推送的包,不进清单、不发布安装包;达到可推送标准后才进合作版通道。

## 防传播声明

本仓库仅发布 Blue课表更新清单与官方安装包。未经作者书面许可,禁止复制、转载、二次分发、改包、冒充官方渠道传播或用于牟利;请只从本仓库与作者公布的渠道获取安装包,并核对清单 SHA-256 与签名证书。保留全部权利,未授予任何开源许可证。

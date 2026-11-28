# Testing — luci-app-substore

自 2.8.0 起后端整体为 ucode。仓库**不含**测试目录（`/tests/` 已加入
`.gitignore`，本机旧 Lua 测试保留在本地、不再随仓库发布）。验证分三层：

## 1. 静态检查（无需设备）

在装有 ucode 的设备或构建机上：

```sh
# 模块与控制器
ucode -c -s root/usr/share/ucode/substore/*.uc
ucode -c -s root/usr/share/ucode/luci/controller/admin/substore.uc
# 模板（.ut 专用编译检查）
ucode -T -c root/usr/share/ucode/luci/template/substore/*.ut
# cron 脚本
sh -n root/usr/bin/substore-cron.sh
```

## 2. 模块冒烟（设备上）

核心模块不依赖 `luci.*`，可直接在设备上加载：

```sh
ucode -L /usr/share/ucode -e 'const c = require("substore.core"); print(length(c.list()[0]), "\n")'
ucode -L /usr/share/ucode -e 'const p = require("substore.parser"); print(p.detect("vmess://e30="), "\n")'
/usr/bin/substore-cron.sh            # 更新全部已启用订阅
/usr/bin/substore-cron.sh s00000001  # 更新单条
```

## 3. 集成验证（目标设备，逐页）

1. 添加远程订阅 → 手动更新 → 节点数 / 更新时间 / 错误状态正确
2. 编辑表单回显：名称 / URL / 代理 / 客户端类型（UA 预设选中）/
   定时（勾选 + 五段 cron 选中）/ 规则（开关、关键词、协议、去重、重命名）
   保存后重新打开，全部与提交值一致
3. 本地订阅：文本导入与表单录入各建一条；空名称 / 空内容被拒绝并回显原因
4. 混合格式文本导入：URI + WireGuard `.conf` 混贴 → 明确报错并列出来源格式
5. 组合订阅：建 A+B 组合 → 删除 A → 组合节点数立刻只剩 B 的，来源列不出现裸 id；
   来源删光时报错而不是静默 0 节点
6. 批量删除：表头全选 / 单选；未勾选时点删除不删除任何东西
7. 节点页：筛选、排序、行内改分组、单条编辑 / 删除、批量删除
8. 探测：TCPing / Ping / URL 测试返回 JSON（成功数、平均延迟）；伪造 token 返回 403
9. 输出页：15 种格式均可生成；未解析节点时格式下拉置灰
10. 订阅链接：`/substore/download?token=...&target=ClashMeta` 在未登录状态可拉取；
    错误 token 返回 404
11. 定时更新：勾选并保存后 `/etc/cron.d/substore` 重写；手动执行
    `substore-cron.sh` 能更新全部已启用订阅，退出码反映失败数
12. 表单 token：缺 token / token 不匹配的 POST 被拒绝并**显示原因**
13. ACL：非授权 LuCI 用户看不到入口，直接访问 URL 返回 403
14. 主题：luci-theme-bootstrap 与 luci-theme-argon 3.x 分别在亮色 / 暗色下逐页
    检查（argon 2.x 设备上未装，仅对照上游 CSS 核对变量表）；颜色取自主题变量
    或按模式切换的兜底色，无不可读文本、无竖排表头；`selected` / `checked`
    属性在渲染结果中正确带空格分隔（ucode 模板会裁掉 `{%` 前的空白，
    条件属性必须把空格写在块体内）
15. i18n：中文环境逐页检查无英文残留；英文环境（不装翻译包）无中文残留

## 安全测试

- SSRF：内网 / 回环 / 链路本地地址的订阅 URL 被拒绝
- 大响应：超过大小上限被截断并报错（curl 路径在请求前拦截）
- 恶意 Base64 / JSON / YAML：解析失败不崩溃，错误可读
- 公开下载端点（免登录）：只接受合法 token，路径固定，无命令拼接

## 回归测试

每次发布前：静态检查全绿 → 设备上按上面清单逐项验证 → 截图/日志留档。

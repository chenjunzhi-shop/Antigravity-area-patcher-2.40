# Open AG Patcher（2.40.0 适配版）

来源：trustybird/AvenCores-open-antigravity-patcher v1.3.8 + 三处本地适配：

1. **language_server hasValidAuth 门（x64 签名放宽）** —— 2.40.0 在 mov rsp 与 mov [rsp+0x60] 之间多了 4 字节指令，签名通配从 2 字节放宽到 4 字节。
2. **agy CLI eligibility 门（x64 rcx 变体）** —— 2.40.0 重编译后标记寄存器 rax→rcx，签名重写为完整 prologue（16 字节核心），修复字节 `48 85 c9 90`（test rcx,rcx + nop）。
3. **新增客户端门 `ineligible → inexigible`** —— 2.35.1+ 按 protobuf 字段名 `ineligible` 匹配服务器响应并拦截计划页；等长改名（10 字节×30 处）使客户端忽略该拒绝。移植自上游 PR #12。

## 用法

1. 完全关闭 Antigravity
2. 右键以管理员身份运行本 exe
3. 菜单 `2` 打 language_server 补丁（两道门一起打：auth + client gate）
4. 菜单 `3` 打 agy CLI 补丁
5. 重启 Antigravity

`RESTORE → 6/7` 可从备份回滚。

## 注意

- Antigravity 自动更新会重写二进制，补丁失效后重跑本工具即可
- 服务器侧仍按 IP 判定地区，账号地区不支持时可能仍会遇到 Google API 侧错误

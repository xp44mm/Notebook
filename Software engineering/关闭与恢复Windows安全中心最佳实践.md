# Windows 安全中心服务：彻底关闭与完整恢复最佳实践

关闭 Microsoft Defender 实时防护、并停止安全中心服务 wscsvc
「启用 Windows 安全中心服务」
关闭与恢复流程同构，均需「UI 关篡改保护 + 提权写组策略/MpPreference/防火墙 + SYSTEM 计划任务写服务 Start」三步配合；删组策略键需要提权，但实测即使 SYSTEM 身份也可能被系统拒绝（见第二节第 1 步）。


## 一、彻底关闭（按序执行）

### 1. 检查是否用户已经关闭所有可以手动关闭的选项，如果没有给出路径提示用户去关闭。

### 2. 组策略 + MpPreference（提权 PowerShell）
```powershell
# 组策略：禁用防病毒
New-Item -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows Defender' -Force
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows Defender' -Name 'DisableAntiSpyware' -Value 1 -Type DWord

# 组策略：禁用实时防护各组件
New-Item -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows Defender\Real-Time Protection' -Force
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows Defender\Real-Time Protection' -Name 'DisableRealtimeMonitoring' -Value 1 -Type DWord
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows Defender\Real-Time Protection' -Name 'DisableBehaviorMonitoring' -Value 1 -Type DWord
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows Defender\Real-Time Protection' -Name 'DisableOnAccessProtection' -Value 1 -Type DWord
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows Defender\Real-Time Protection' -Name 'DisableIOAVProtection' -Value 1 -Type DWord

# 组策略：禁用云保护
New-Item -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows Defender\SpyNet' -Force
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows Defender\SpyNet' -Name 'DisableBlockAtFirstSeen' -Value 1 -Type DWord
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows Defender\SpyNet' -Name 'SubmitSamplesConsent' -Value 2 -Type DWord

# PowerShell：关闭各防护模块
Set-MpPreference -DisableRealtimeMonitoring $true -DisableBehaviorMonitoring $true -DisableIOAVProtection $true -DisableBlockAtFirstSeen $true -SubmitSamplesConsent 2 -MAPSReporting 0
```
> 注（2026-12-06 实测）：`DisableAntiSpyware` 在 Windows 11 上已废弃，写入会成功，但**重启后该值被系统自行删除**，根键变空。真正起作用的是 `Real-Time Protection`、`SpyNet` 两个子键下的 6 个值，重启后依然保留。

### 3. 关闭防火墙
```powershell
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False
```

### 4. 禁用计划任务
```powershell
Get-ScheduledTask -TaskPath '\Microsoft\Windows\Windows Defender\' | Disable-ScheduledTask
```
> 注（2026-12-06 两次重启实测修正）：计划任务**仍保持 Disabled**，并不会被系统恢复为 Ready。旧记录的「自动恢复」未复现，恢复时第 4 步的 `Enable-ScheduledTask` 是必需的。

### 5. SYSTEM 权限写服务 Start=4（关键步骤）
- 管理员直接写 `Start=4` 会被系统自动还原为默认值（3/2），**必须 SYSTEM 权限**通过计划任务执行
- 对象：`SecurityHealthService`（界面服务）、`wscsvc`（状态服务）
- 方法：`schtasks /Create /TN ... /RU SYSTEM /RL HIGHEST /F` + `schtasks /Run`，脚本内 `Set-ItemProperty ... -Name 'Start' -Value 4`
- `Stop-Service` 即使 SYSTEM 也会报「无法打开服务」（WdFilter 内核驱动拦截），设 `Start=4` 后依赖重启或延迟停止

### 6. 重启
- 服务按 `Start=4` 不启动；通知中心弹出「启用 Windows 安全中心服务 / Windows 安全中心服务已关闭」即成功
- WinDefend 服务进程仍运行（内核级自我保护 WdFilter.sys 拦截 OpenService），空转但不执行防护，属正常

---

## 二、完整恢复（按序执行）

### 1. 删除组策略键（提权；SYSTEM 也可能被拒）
- 实测：管理员 `Remove-Item` 报「尝试执行未经授权的操作」删除失败；子键与值其实已被删掉，仅剩空壳根键
- 第二次复现（2026-12-06）：SYSTEM 计划任务内执行**同样**报「尝试执行未经授权的操作」，SYSTEM 对该根键也不够权限；但子键与值仍被删净（复查：子键数 0、根键值列表为空）
- 空壳根键无法清除：管理员 `reg delete /f` 返回「操作成功完成」，键随即被系统重建，`Test-Path` 仍为 True。无值无子键，不影响恢复效果
- 正确：SYSTEM 计划任务执行（能删值，删不掉空壳）
```powershell
Remove-Item 'HKLM:\SOFTWARE\Policies\Microsoft\Windows Defender' -Recurse -Force
```

### 2. 恢复 MpPreference（提权）
```powershell
Set-MpPreference -DisableRealtimeMonitoring $false -DisableBehaviorMonitoring $false -DisableIOAVProtection $false -DisableBlockAtFirstSeen $false -SubmitSamplesConsent 1 -MAPSReporting 2
```

### 3. 恢复防火墙
```powershell
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True
```

### 4. 启用计划任务
```powershell
Get-ScheduledTask -TaskPath '\Microsoft\Windows\Windows Defender\' | Enable-ScheduledTask
```

### 5. SYSTEM 权限恢复服务 Start（同关闭方法）
- `SecurityHealthService` Start=3（Manual）、`wscsvc` Start=2（Automatic）

### 6. 重启 + 必要时手动启动
- 实测：重启后 `SecurityHealthService` 自动 Running；`wscsvc` 可能仍 Stopped，可 `Start-Service wscsvc` 手动拉起（实测成功）
- 若仍失败：正常模式多次重启（2-3 次），**勿进安全模式**（无网络）；仍不恢复再试 `sfc /scannow`、`DISM /Online /Cleanup-Image /RestoreHealth`

### 7. UI 重新开启篡改保护（最后一步）
- 路径同关闭：Windows 安全中心 → 病毒和威胁防护 → 管理设置 → 开启「篡改保护」
- 实测修正（2026-12-06）：两次重启后仍为 `False`，注册表 `HKLM\SOFTWARE\Microsoft\Windows Defender\Features\TamperProtection` 保持 4；以管理员写 5 返回「不允许所请求的注册表访问权」。**必须 UI 手动开启，不能依赖自动恢复**。开启后 `IsTamperProtected` 才变为 True，所有程序化修改也会被重新锁死

---

## 三、关键经验（含本会话新发现）

1. **篡改保护是总开关**：开启时一切程序化修改被拦截；必须先 UI 关闭，`Set-MpPreference -DisableTamperProtection` 返回 `0x80004001 (E_NOTIMPL)`，注册表 `TamperProtection` 值无法写入（即使 SYSTEM）
2. **服务 Start 值必须 SYSTEM 权限写**（schtasks /RU SYSTEM），管理员写入会被系统自动还原
3. **删组策略键提权也未必够**：管理员与 SYSTEM 均报「尝试执行未经授权的操作」，但子键与值的删除已生效，仅空壳根键残留且无法清除（`reg delete /f` 报成功后键被重建）
4. Stop-Service / Start-Service 对 SecurityHealthService、wscsvc 会被 WdFilter 内核驱动拦截，依赖重启；恢复后 wscsvc 可手动 `Start-Service` 拉起
5. **PS 5.1 脚本必须 UTF-8 BOM 或纯 ASCII**，否则中文注释导致解析错误（本会话脚本均为 UTF-8 BOM + CRLF，执行成功）
6. **计划任务禁用后不会自动恢复为 Ready**（2026-12-06 两次重启均保持 Disabled），恢复必须先 `Enable-ScheduledTask`
7. **关闭前先判定起点是否「半关闭」**：本次接手时 `RealTimeProtectionEnabled=False`、`IsTamperProtected=False`，但组策略键为空、服务 Start 仍为 3/2。此状态下第一节第 2 步的作用是「补写策略」，而非「从开启态关闭」；判定口径为 `Get-MpComputerStatus` + 组策略键是否存在 + 注册表 Start 值三者交叉
8. **`Unregister-ScheduledTask` 在 PS 5.1 没有 `-Force` 参数**，传了会报「找不到与参数名称"Force"匹配的参数」，临时计划任务残留；清理只能 `-Confirm:$false` 或不带参数重跑
9. **防火墙关闭后 `MpsSvc`、`BFE` 服务仍为 Running**，只有三个配置文件的 `Enabled` 变 False；验证时以 `Get-NetFirewallProfile` 为准，不要看服务状态误判为未关闭

---

## 四、验证命令

```powershell
# Defender 防护状态（期望按需 True/False）
Get-MpComputerStatus | Select-Object RealTimeProtectionEnabled, BehaviorMonitorEnabled, IoavProtectionEnabled, IsTamperProtected

# 防火墙
Get-NetFirewallProfile | Select-Object Name, Enabled

# 服务
Get-Service WinDefend, SecurityHealthService, wscsvc, WdNisSvc | Select-Object Name, Status, StartType

# 计划任务
Get-ScheduledTask -TaskPath '\Microsoft\Windows\Windows Defender\' | Select-Object TaskName, State
```

---

## 五、风险提示

- 关闭后系统无病毒防护、无防火墙、无安全中心监控；勿运行来源不明的程序或打开可疑附件
- 建议完成需要的操作后尽快按第二节恢复防护
- WinDefend 进程仍在运行但无防护，不要误以为系统仍受保护

---

## 六、自动化执行环境备注（2026-12-06 补充）

- 在 WorkBuddy 等带命令校验的自动化执行环境中，尝试以 `Start-Process -Verb RunAs` 自动拉起提权进程会被运行时安全策略拦截，报错：`Start-Process with a shell/interpreter/LOLBin/system-tool target spawns a child process that bypasses PowerShell command validation`。
- 该拦截属于执行环境的内置安全护栏，不是本指南中的可配置项；不应通过改用其他等价调用方式绕过。
- **2026-12-06 补充：该限制并非所有环境都有。** 在豆包 Agent 的「完全访问」模式下，`Start-Process -Verb RunAs` 可正常拉起提权进程，只需用户点一次 UAC，关闭与恢复全程可自动化；上述拦截仅在 WorkBuddy 这类带命令校验的环境成立。
- 遇到该限制时，需由用户自行打开管理员终端，手动运行下列脚本（脚本为纯 ASCII，兼容 PS 5.1）：
  - 主脚本：`C:\Users\cuishengli\WorkBuddy\2026-12-06-15-19-04\disable_defender.ps1`
  - SYSTEM 辅助脚本：`C:\Users\cuishengli\WorkBuddy\2026-12-06-15-19-04\sys_set_defender_start.ps1`（由主脚本通过 SYSTEM 计划任务自动调用，无需单独运行）
- 手动命令：`powershell -NoProfile -ExecutionPolicy Bypass -File "C:\Users\cuishengli\WorkBuddy\2026-12-06-15-19-04\disable_defender.ps1"`
- 日志：`disable_defender.log`、`sys_helper.log`（与主脚本同目录）。执行完成后仍需按本文第一节第 6 步手动重启。
- **注意：上述 `disable_defender.ps1` 实际从未执行成功**（同目录无任何 `.log`，也没有其他执行痕迹）。且脚本内 `Unregister-ScheduledTask -Force` 在 PS 5.1 会报错并残留任务，复用前必须删掉 `-Force`。

---

## 七、2026-12-06 第二次复现的差异清单

本节记录一次完整的「关闭 → 重启 → 恢复 → 重启」全流程实测，与正文各条的差异。

| 项目 | 原记录 | 本次实测 |
|---|---|---|
| `DisableAntiSpyware` | 关闭 Defender 的有效手段 | 写入成功，重启后被系统删除，根键变空 |
| Defender 计划任务 | 禁用后会被自动恢复为 Ready | 两次重启均仍为 Disabled |
| 删组策略键 | SYSTEM 可清理空壳根键 | SYSTEM 同样被拒；`reg delete /f` 报成功后键被重建 |
| 篡改保护 | 重启后自动恢复为 True | 两次重启仍 False，管理员写 5 被拒，只能 UI 开启 |
| `Start-Process -Verb RunAs` | 被运行时安全策略拦截 | 豆包 Agent 完全访问模式下可用，可全自动 |
| `Unregister-ScheduledTask -Force` | 示例脚本中使用 | PS 5.1 无此参数，报错并残留任务 |

其余一致项：服务 `Start=4` 必须 SYSTEM 写入；`Stop-Service`/`Start-Service` 被 WdFilter 拦截需靠重启；重启后 `SecurityHealthService` 自动 Running、`wscsvc` 仍 Stopped 可提权 `Start-Service` 拉起；删键后仅剩空壳根键。

本次日志留档：`C:\Users\cuishengli\Doubao\chats\2026-12-06\new-chat-3\` 下的 `disable_defender.log`、`sys_helper.log`、`restore_defender.log`、`sys_restore_helper.log`、`restore_startservice.log`、`tamper.log`。

# Andclaw + Gemini + Telegram 手机控制完整教程

> 实测日期：2026-12-13  
> 实测设备：Samsung Galaxy S26 Ultra（SM-S948B，One UI 9.0 / Android 17）  
> 目标：不用 Root，通过 Telegram 给机器人发一句话，让 AI 在手机上看屏幕、点按、滑动、打开应用。

## 一、先说清原理

这套方案由三部分组成：

1. **Andclaw**：装在手机上的执行端。它用安卓无障碍服务读取当前界面、截图、模拟点按和滑动，不需要 Root。
2. **大模型 API**：负责理解指令、看界面、决定下一步点哪里。本教程用 Google Gemini 免费 API。
3. **Telegram 机器人**：负责远程发指令。你在 Telegram 里给自己的机器人发“打开设置”，Andclaw 收到后在手机上执行，再把结果发回 Telegram。

注意：

- Andclaw 是独立 AI，不是 Muse 本身；Muse 不能直接通过 Andclaw 控制手机。
- 执行时，屏幕内容/界面信息会发给大模型服务商。银行、支付、验证码、密码、私人聊天等敏感界面不要让它操作。
- 不要开启 Andclaw 的 Device Owner（设备所有者）模式，那需要恢复出厂设置，普通使用不需要。
- API Key 和 Telegram Bot Token 都是密码级凭证。不要发到公开仓库、群聊或截图里；泄露后立即删除重建/重置。

## 二、准备清单

- 一台安卓手机（Android 12 以上；本教程在 Android 17 实测）
- Andclaw 1.2.0（官方 GitHub：andforce/Andclaw）
- Telegram 账号
- Google 账号（申请 Gemini API Key 用）
- 能访问 Google AI Studio / Gemini API 的网络。AI Studio 有地区限制；如果页面跳到 available-regions，说明当前网络地区不受支持，需要换到受支持地区的网络再申请。申请完成后，手机端调用 API 也需要能连通 Google 服务。

## 三、安装 Andclaw 并开权限

1. 从 Andclaw 官方 GitHub Releases 下载 APK 并安装。
2. 打开 Andclaw，按提示开启：
   - 无障碍服务：系统设置 → 无障碍 → 已安装的应用 → Andclaw → 开启。
   - 悬浮窗/在其他应用上层显示：允许。
3. 建议把 Andclaw 的电池设置设为“不受限制”，避免后台被系统杀掉后机器人不响应。
4. 先不要填 Device Owner 相关选项。

## 四、申请 Gemini API Key（免费，不绑卡）

1. 用电脑或手机浏览器打开 Google AI Studio 的 API Keys 页面：

   `https://aistudio.google.com/api-keys`

2. 用 Google 账号登录。
3. 如果页面提示地区不支持（available-regions），换受支持地区的网络后重试；不要反复刷新。
4. 点击创建 API Key（Create API key）。
5. 选择或新建一个项目（例如 Default Gemini Project）。
6. 创建成功后页面会显示完整 Key。点击“复制密钥”，立刻粘贴到 Andclaw 或自己的密码管理器里。
7. Key 只完整显示这一次附近的流程里；列表页通常只显示一部分。没复制到就重新创建一个，不要把 Key 截图发给别人。

免费额度说明（2026-12-13 实测观察，额度以你 AI Studio 项目页面为准，不同项目可能不同）：

- `gemini-3.5-flash-lite`：约每天 500 次、每分钟 15 次，速度快，适合 Andclaw 日常点按任务。
- `gemini-3.8-flash`：约每天 20 次，思考更深、更慢。
- `gemini-4-hydrogen`：更强，但同样约每天 20 次，只适合偶尔复杂任务。

为什么日常选 Flash-Lite：Andclaw 每看一次屏幕、每操作一步都要调用一次模型，一个任务可能调用好几次。每天 20 次很快用完；Flash-Lite 的额度才够日常跑。

## 五、在 Andclaw 里填 Gemini 配置

打开 Andclaw → AI 设置 → AI API 配置，按下面填：

- Provider：`OpenAI`（这里选的是 OpenAI 兼容接口，不是真的用 OpenAI）
- Base URL：

  `https://generativelanguage.googleapis.com/v1beta/openai/`

- API Key：粘贴你刚复制的 Gemini API Key（不要写进任何公开文件）
- Model Name（日常推荐）：

  `gemini-3.5-flash-lite`

然后：

1. 点击“测试 API 连接”。
2. 显示“连接成功 / 模型回复：OK”后，点击最下面的“保存”。
3. 如果测试失败，先检查 Base URL 末尾斜杠、模型名拼写、Key 是否复制完整、网络能否访问 Google。

## 六、创建 Telegram 机器人

1. 打开 Telegram，搜索官方 `@BotFather`（认准官方账号，不要点仿冒的）。
2. 给 BotFather 发送：

   `/newbot`

3. 按提示先起一个显示名称，例如：

   `My Phone`

4. 再起一个用户名，必须以 `bot` 结尾且全网唯一，例如：

   `your_phone_bot`

   如果提示已被占用，换一个名字再试。
5. 创建成功后，BotFather 会发一串 Token，格式类似：

   `123456789:AAxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

   这串就是机器人密码。长按复制，不要截图外发，不要写进 GitHub。
6. 在 Telegram 搜索你刚创建的机器人用户名（例如 `@your_phone_bot`），打开对话，先发一条 `/start`。

## 七、把 Telegram 机器人连到 Andclaw

1. 打开 Andclaw。
2. 进入 AI 设置。
3. 往下滑到“远程连接”。
4. 点击“配置远程连接”。
5. 选择 Telegram，粘贴 BotFather 给的 Token。
6. 保存并启动连接。
7. 显示“Telegram · 已连接”就是连上了。
8. 回到自己机器人的对话，发送 `/status`，核对返回的 Chat ID 是你自己这段对话的。Andclaw 官方说明里，截图等媒体回传受 Chat ID 白名单约束；不要把机器人当公开入口用，也不要把机器人用户名发到公开地方招人试。

## 八、第一次测试

1. 回到 Telegram，打开你自己的机器人对话（不是 BotFather）。
2. 发送：

   `打开设置`

3. 把手机切到桌面，不要手动操作，等它自己打开设置。
4. 如果它卡住或乱点，立刻给机器人发送：

   `/stop`

5. 停止成功后，再发新指令。

常见指令例子：

- `打开设置`
- `打开微信`
- `回到桌面`
- `打开浏览器，搜索天气预报`
- `/status`（查 Agent 是运行中还是空闲、当前任务和 Chat ID；任务忙时也能查）
- `/stop`（停止当前任务；任务忙时也能发）

指令要具体：一句话说清打开哪个应用、做什么。太模糊的指令（例如“你可以做什么”）它可能长时间思考或乱操作。

## 九、我们实测踩过的坑

1. **Groq 先行但不理想**：先试了 Groq 的 `openai/gpt-oss-120b`（Base URL `https://api.groq.com/openai/v1`），能连通、能操作，但免费额度容易 429 限流，模型也偏弱。后来换成 Gemini。
2. **Kimi 没用**：考虑过 Moonshot/Kimi，但出于数据安全顾虑放弃，改用国外免费服务。
3. **AI Studio 地区限制**：手机网络打开 AI Studio 被重定向到 available-regions，提示地区不支持；换到受支持地区网络后才创建成功。遇到这个页面不要怀疑账号，先换网络。
4. **Key 复制不到**：在云端/远程浏览器里点“复制密钥”，复制的是那个浏览器的剪贴板，不是你手机的。正确做法是在自己手机/电脑浏览器登录 AI Studio 后复制，再粘贴到 Andclaw。
5. **指令发错对象**：第一次把“打开设置”发给了 BotFather，那是建机器人的官方账号，不会执行。要发给自己创建的机器人。
6. **任务卡住**：Gemini 3.8 Flash 执行“打开设置”时卡住，用 `/stop` 停掉。换 Flash-Lite 后重新测试。
7. **429 限流**：免费 API 都有频率/每日额度。429 就是限流，等一会儿或换额度更高的模型，不要连续猛发指令。

## 十、安全清单

- API Key、Bot Token 不进 GitHub、不进截图、不进群聊。
- 本教程所有凭证位置都用占位说明，没有真实 Key/Token。
- 如果 Token 已经发到聊天或截图里，按下面重置，旧 Token 立刻作废：
  1. 打开 Telegram 的 `@BotFather`，发送 `/mybots`。
  2. 选择你的机器人 → `API Token` → `Revoke current token`。
  3. BotFather 会发一串新 Token，长按复制，不要截图外发。
  4. 打开 Andclaw → AI 设置 → 远程连接 → 配置远程连接 → Telegram，把旧 Token 删掉，粘贴新 Token。
  5. 保存并启动连接，显示“Telegram · 已连接”后，回机器人对话发送 `/status` 验证。
- 如果 API Key 泄露，去 AI Studio 删除该 Key 并新建。
- 不要让 Andclaw 操作银行、支付、验证码、密码管理器、私人聊天。
- 不用时可以在 Andclaw 里停掉远程连接，或关闭无障碍服务。

## 十一、故障排查

| 现象 | 先查什么 |
| --- | --- |
| AI Studio 跳 available-regions | 当前网络地区不受支持，换受支持地区网络 |
| 测试 API 连接失败 | Base URL、模型名、Key 完整性、Google 网络连通性 |
| 机器人不回消息 | Andclaw 是否被杀后台、远程连接是否已连接、Token 是否填对 |
| 发指令没反应 | 是否发给了自己的机器人而不是 BotFather；先发 `/start` |
| 任务卡住/乱点 | 立刻发 `/stop`，切回桌面再重试 |
| 429 | 免费额度限流，等一会儿或换 Flash-Lite |
| 每天很快没额度 | 在用 3.8 Flash/Hydrogen（约 20 次/天），日常换 Flash-Lite |

## 十二、最终配置速查

```text
Andclaw Provider: OpenAI
Base URL: https://generativelanguage.googleapis.com/v1beta/openai/
API Key: <你的 Gemini API Key，不要公开>
Model Name: gemini-3.5-flash-lite
远程连接: Telegram Bot Token <不要公开>
停止任务: /stop
```

## 参考

- Andclaw：GitHub `andforce/Andclaw`
- Google AI Studio API Keys：https://aistudio.google.com/api-keys
- Telegram BotFather：`@BotFather`

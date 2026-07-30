# onetest v0.1.0

首个 Android 封测互助客户端版本。  
First Android closed-testing companion release.

## 功能 / Features

- 与网页端共用 Supabase 邮箱 Magic Link 登录。
- 显示当前用户参加过的全部拼团。
- 拼团正好满 20 人后开放应用主页。
- 检测当前拼团 20 个应用的本机安装状态。
- 显示每个应用 `已安装 x/20 人`。
- 点击应用查看 20 位成员的状态，成员名称使用其应用名称，不显示邮箱。
- 已安装时打开应用，未安装时打开 Google Play 下载链接。
- 进入页面、返回前台和手动刷新时同步。
- 中文和英文界面。

---

- Shared Supabase email magic-link sign-in with the website.
- Lists all groups joined by the current user.
- Opens an app group only when it has exactly 20 members.
- Detects the local installation state of the group's 20 apps.
- Shows `installed x/20` for every app.
- Shows all 20 member states by app name without exposing email addresses.
- Opens an installed app or its Google Play download page.
- Syncs on entry, foreground resume, and manual refresh.
- Chinese and English user interfaces.

## 安装 / Install

下载 `onetest-v0.1.0.apk`。Android 会提示允许从当前来源安装应用。安装后使用与
网页端一致的邮箱登录。

Download `onetest-v0.1.0.apk`. Android may ask you to allow installation from
the current source. Sign in with the same email used on the website.

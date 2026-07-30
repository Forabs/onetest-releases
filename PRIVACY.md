# onetest 隐私说明 / Privacy Notice

生效日期 / Effective date: 2026-07-31

## 中文

`onetest` 是 Google Play 封测互助服务的辅助客户端。

客户端会使用：

- 用于 Supabase Magic Link 登录的邮箱；
- 当前账号已有的拼团、应用名称、包名和 Google Play 链接；
- 保存在本机的随机安装标识；
- 当前拼团分配的 20 个包名是否存在，以及检测时间。

客户端不会收集：

- 手机中的完整应用列表；
- 联系人、照片、精确位置、广告标识或付款信息；
- 其他拼团成员的邮箱；
- 20 个测试应用的使用时长或应用内行为。

因为每团的包名由后台动态下发，无法在 APK 中静态声明，客户端需要 Android
广泛应用可见性权限。代码只检查后台返回的 20 个包名，不会枚举或上传完整应用列表。

安装结果保存在现有 Supabase 项目中，只向同一满员拼团的已登录成员展示。用户对同一团、
同一应用的最后一次上报会覆盖此前结果。

## English

`onetest` is a companion client for a Google Play closed-testing group service.

The app uses:

- The email entered for Supabase magic-link authentication.
- Groups, app names, package names, and Google Play links already associated
  with the account.
- A random installation identifier stored on the device.
- Whether each of the 20 package names assigned to the current group exists,
  plus the check time.

The app does not collect:

- The phone's complete installed-app list.
- Contacts, photos, precise location, advertising identifiers, or payment data.
- Other group members' email addresses.
- Usage time or in-app activity from the 20 tested apps.

Package names are supplied dynamically per group and cannot be declared
statically in the APK, so Android broad package visibility is required. The
code checks only the 20 backend-provided names and never enumerates or uploads
the complete installed-app list.

Installation results are stored in the existing Supabase project and shown
only to authenticated members of the same complete group. The latest report
replaces that user's earlier result for the same group and app.

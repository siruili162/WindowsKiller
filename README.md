# WindowsKiller
有破坏性的电脑病毒，目前不是特别完善（切勿在物理机上运行！）

代码执行的详细步骤

步骤 1：初始化阶段 - 隐藏窗口 + 权限校验
隐藏控制台窗口：程序启动后调用hideConsoleWindow()，通过GetConsoleWindow()获取控制台窗口句柄，再用ShowWindow(hwnd, SW_HIDE)隐藏窗口，让用户无法察觉程序运行。
管理员权限校验与提权：
调用isRunningAsAdmin()，通过 Windows 安全 API 检查当前进程是否拥有管理员权限（验证令牌是否属于管理员组）；
如果非管理员权限，调用runAsAdmin()，通过ShellExecuteExA以runas（管理员）方式重新启动自身程序，随后退出原进程（ExitProcess(0)），确保后续操作拥有足够权限。

步骤 2：持久化 - 设置开机自启
调用setAutoStart()，操作 Windows 注册表：
打开注册表路径HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run（该路径下的键值对应开机自启程序）；
创建名为SystemService的注册表项，值为当前程序的绝对路径，实现 “开机自动运行”，确保恶意程序持续驻留系统。

步骤 3：条件判断 - 区分目标 / 非目标主机
调用exec("hostname")执行系统命令获取当前主机名；
判断主机名是否为RM603-01：
若是目标主机：执行核心恶意破坏操作；
若不是目标主机：执行静默信息收集操作。

步骤 4-1：目标主机（RM603-01）- 执行破坏性操作（executeMaliciousActions()）
该函数包含 9 类破坏性行为，按执行顺序：
弹出警告弹窗：通过MessageBoxA显示 “Your system has been compromised!”（系统已被入侵）的警告框，带有警告图标。
禁用任务管理器：修改注册表HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Policies\System，添加DisableTaskMgr键值并设为 1，禁用 Windows 任务管理器（用户无法结束进程、查看系统状态）。
终止安全软件进程：
定义常见安全软件进程名（卡巴斯基、比特梵德、Windows Defender、诺顿、麦咖啡等）；
调用killProcessByName()，通过CreateToolhelp32Snapshot遍历系统所有进程，匹配进程名后用OpenProcess+TerminateProcess强制终止安全软件，解除防护。
创建垃圾文件消耗磁盘空间：调用createJunkFiles()，在C:\Windows\Temp目录下生成 100 个随机文件名的.tmp垃圾文件，每个文件写入随机字符，消耗磁盘空间。
修改系统关键文件：调用modifySystemFiles()：
追加修改C:\Windows\System32\drivers\etc\hosts文件，将谷歌、脸书等域名指向 127.0.0.1（本地回环），阻断这些网站访问；
在C:\Users\Public目录创建startup.bat批处理文件，内容为无限循环每 5 秒启动记事本（notepad.exe），导致系统资源耗尽。
拒绝服务攻击（DOS）：循环 50 次启动 CMD 窗口，每次显示 “Your system is compromised!” 并延迟 500ms，大量创建 CMD 进程占用系统资源，导致系统卡顿。
强制删除重要文件夹：调用deleteFolderWindows()，执行rd /s /q命令强制删除：
C:\Users\Public\Documents（公共文档）；
C:\Windows\Temp（系统临时文件）；
C:\Users\Public\Downloads（公共下载）；
这些目录的删除会导致用户数据丢失、系统临时文件异常。
加密用户文档（模拟勒索病毒）：遍历C:\Users\*\Documents下的所有文件，通过 XOR 异或加密（密钥 0x55）将文件内容加密后另存为.encrypted后缀文件，删除原文件，导致用户文档无法正常打开。
修改系统注册表破坏内存管理：修改HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management下的ClearPageFileAtShutdown键值为 0，关闭 “关机时清理页面文件” 功能，破坏系统内存安全机制。

步骤 4-2：非目标主机 - 静默收集系统信息
调用exec()执行系统命令：
ipconfig /all：收集网卡、IP 地址、DNS 等网络配置信息；
systeminfo：收集系统版本、硬件配置、补丁信息等全量系统信息；
将收集到的主机名、IP 配置、系统信息写入隐蔽路径C:\Windows\System32\log.txt；
程序静默休眠 30 秒（Sleep(30000)）后退出，全程无界面、无提示，隐蔽性极强。

步骤 5：程序结束
所有操作执行完毕后，main函数返回 0，程序退出（但开机自启已设置，下次开机会再次运行）。

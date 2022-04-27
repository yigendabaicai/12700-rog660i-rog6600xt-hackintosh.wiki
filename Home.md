# 基本介绍
<img width="584" alt="截屏2022-04-27 15 30 27" src="https://user-images.githubusercontent.com/74301734/165465222-148a7549-0434-44be-af4e-f7b6693d2942.png">

适用于 12700 + ROG B660I GAMING WIFI DDR5 + 6600XT 黑苹果引导文件

基于 OpenCore 0.8.0 版本，机型 MacPro 7,1，系统 MacOS 12.3.1

本 EFI 参考其他基于 12代 引导与查阅资料，去除不必要的驱动并更新到最新版本

# 本机配置
<img width="616" alt="截屏2022-04-27 15 26 16" src="https://user-images.githubusercontent.com/74301734/165464452-ba188d28-c0ac-476b-8daf-8534977aac91.png">

# 使用情况

cpu正常，节能三项，睡眠正常，唤醒正常，usb2/3正常，声卡正常（前置麦克风暂时无法使用，待解决），I225-V有线网卡可用，Intel Wi-Fi正常（蓝牙不可用）。

# BIOS设置

参见opencore官方说明。

# 解决I225-V在macOS Monterey 12.3.1 不可用的问题

<img width="1920" alt="截屏2022-04-27 09 32 32" src="https://user-images.githubusercontent.com/74301734/165465747-d852a43b-dbb2-42f4-a856-320bdfde46a9.png">
启动参数添加：e1000=0，删除fakeid等kext，DP里的device-id删除，保留在kernel-patch里的补丁。

# 不会用上传文件功能（I don't know how to upload my EFI files)

阿里云（alidrive）：「EFI」https://www.aliyundrive.com/s/kr4tQovzeFx 提取码: 95ms


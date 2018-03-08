# WBF Driver Download

## v3.5.2.10

### Release Note
- [x] Issue to fix is that after doing smart learning for times, template will be corrupted.

### Download Link
[Win10_RS2 x64 WBF v3.5.2.10 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/V3.5.2.10/ETU801_3.5.2.10_win10_rs2_wbf_whql_x64.zip)

[Win10_RS2 x86 WBF v3.5.2.10 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/V3.5.2.10/ETU801_3.5.2.10_win10_rs2_wbf_whql_x86.zip)

[Win10_RS3 x64 WBF v3.5.2.10 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/V3.5.2.10/ETU801_3.5.2.10_win10_rs3_wbf_whql_x64.zip)

[Win10_RS3 x86 WBF v3.5.2.10 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/V3.5.2.10/ETU801_3.5.2.10_win10_rs3_wbf_whql_x86.zip)
***
## v3.5.2.9

### Release Note
- [x] Win10 WHQL certification passed
- [x] Including “add-on pack” to the driver.
- [x] Including new matching algorithm.
- [x] Including Customer ID testing.

### Download Link
[Win10_RS2 x64 WBF v3.5.2.9 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/3.5.2.9/ETU801_3.5.2.9_win10_rs2_wbf_whql_x64.zip)

[Win10_RS2 x86 WBF v3.5.2.9 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/3.5.2.9/ETU801_3.5.2.9_win10_rs2_wbf_whql_x86.zip)

***
## v3.5.2.8

### Release Note
- [x] Win7 WHQL certification passed
- [x] Including new matching algorithm.

### Download Link
[Win7 x64 WBF v3.5.2.8 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/untagged-d1b4718aebcd0991007b/ETU801_3.5.2.8_win7_wbf_whql_x64.zip)

[Win7 x86 WBF v3.5.2.8 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/untagged-d1b4718aebcd0991007b/ETU801_3.5.2.8_win7_wbf_whql_x86.zip)

***
## v3.5.2.7

### Release Note
- [x] Win7 WHQL certification passed
- [x] Improvement on image quality on noisy notebook environment
- [x] Add LED control through MP tool.
- [x] Update log information, and resolve wrong image log flags.

### Download Link
[ATKey.Hello InstallShield 3.5.2.7 4in1 driver (update on 2017/03/15)](https://github.com/AuthenTrend/ATKey.Hello/releases/download/V3.5.2.7/ATKey.Hello.InstallShield.3.5.2.7_4in1_20170315.exe)

[Win10 x64 WBF v3.5.2.7 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/V3.5.2.7/ETU801_3.5.2.7_win10_rs1_wbf_whql_x64.zip)

[Win10 x86 WBF v3.5.2.7 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/V3.5.2.7/ETU801_3.5.2.7_win10_rs1_wbf_whql_x86.zip)

[Win7 x64 WBF v3.5.2.7 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/V3.5.2.7/ETU801_3.5.2.7_win7_wbf_whql_x64.zip)

[Win7 x86 WBF v3.5.2.7 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/V3.5.2.7/ETU801_3.5.2.7_win7_wbf_whql_x86.zip)

***
## v3.5.2.6

### Release Note
- [x] For TMU3132, support InstantGo in Win10. The behavior of driver with below descriptions:
  - When fingerprint verify continues 10 sec, then the dongle will go into detect mode and stop flashing Blue LED to support InstantGo. 
 - When the dongle is in detect mode and detected any finger on or new OS' power-stage changed, the dongle will wakup and start to verify.
- [x] Support clock shift mode to improve image quality on common noise notebook. 

### Download Link 
[Win10 x64 WBF v3.5.2.6 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/v3.5.2.6/ETU801_3.5.2.6_win10_rs1_wbf_whql_x64.zip)

[Win10 x86 WBF v3.5.2.6 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/v3.5.2.6/ETU801_3.5.2.6_win10_rs1_wbf_whql_x86.zip)

***
## v3.5.2.5

### Release Note
- [x] To fix bug: "Resume from sleep, no response sometimes".
- [x] For TMU3132, add LED support since firmware version 1.0.6.1.
- [x] To add new device ID support USB\VID_1C7A&PID_0571 for hello dongle.

### Download Link 
[Win10 x64 WBF v3.5.2.5 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/v3.5.2.5/ETU801_3.5.2.5_win10_rs1_wbf_whql_x64.zip)

[Win10 x86 WBF v3.5.2.5 driver](https://github.com/AuthenTrend/ATKey.Hello/releases/download/v3.5.2.5/ETU801_3.5.2.5_win10_rs1_wbf_whql_x86.zip)

# How To Make the Hello Dongle working on Win7 and Win8
On Win8, Win7, it’s unlikely that Win10 has direct Hello support with enroll tool. So you need to download another enroll tool to enroll your fingerprints. Besides, there are only supported WBF drivers from Windows Update (WU) for Win7 and Win10 now. 

1. For Win8 users, download all in one [WBF driver v3.5.2.7](https://github.com/AuthenTrend/ATKey.Hello/releases/download/V3.5.2.7/ATKey.Hello.InstallShield.3.5.2.7_4in1_20170315.exe) and install this. (Win7 and Win10 users can just install this through WU)

2. Get the enroll tool [WindowsFormsTest](
https://github.com/AuthenTrend/WinBioNET/releases/download/Latest/20170428.5.zip)

3. Unzip 20170428.5.zip and click WindowsFormsTest.exe
4. Plug in Hello Dongle into PC
5. Press Enroll button
6. Start enrollment action and finish enrollment.
7. Use this Hello Dongle to login Windows just by touching Hello Dongle in flashing blue easily to verify your fingerprint under longon screen.
8. NOW, just try it by below operations.

   a. Lock current user by hotkey "Windows + L",

   b. Wake up PC from "Hibernate" or "Sleep" mode.

   c. Reboot PC.
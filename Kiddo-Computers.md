# Disable local installation
- They can install the software locally and family safety will not immediately warn us for blocking
- [how-to-prevent-users-from-installing-programs-in-windows](https://www.thewindowsclub.com/how-to-prevent-users-from-installing-programs-in-windows-7)

## Only install app from Microsoft Store
- Rely on Family Safety to block all app installtions into local profiles
![image](https://github.com/user-attachments/assets/2afde8e5-a793-404e-a35f-d1421285ac69)

# Restrict edge browser
`Computer Policy > Computer Configuration > Administrative Templates > Window Components > Microsoft Edge>Turn off InPrivateBrowsing`
![image](https://github.com/user-attachments/assets/3b3b18cc-1313-41b5-b9ff-9727320daa32)

# Lift pin lock
- https://superuser.com/questions/1757603/unable-to-sign-in-to-windows-11-due-to-failed-sign-in-attempts
```
In my case, the problem was due to the account PIN. The solution is to delete the Ngc folder located at C:\Windows\ServiceProfiles\LocalService\AppData\Local\Microsoft\. If you have access to another Administrator account in the system, this is pretty straightforward.

First, you need to take ownership of the Ngc folder by running takeown /f C:\Windows\ServiceProfiles\LocalService\AppData\Local\Microsoft\Ngc /r /d y on an elevated command prompt. After that, just delete the folder and reboot.

If you do not have access to another account, you need to enable the default administrator user. I did this using chntpw on a live Ubuntu USB.

First, boot to Ubuntu from a USB/CD. Open a terminal and run sudo add-apt-repository universe to enable the universe repository. Then run sudo apt-get update and sudo apt-get install chntpw to install the chntpw package. Now cd into Windows/System32/config on the mounted windows NTFS partition (it must be mounted as read-write for this to work, if it isn't due to system hibernation, refer to [this post](https://superuser.com/questions/964402/is-there-anyway-to-unlock-hibernated-ntfs-partition)). Run chntpw -l SAM in this directory to list the users. Then run chntpw -u <username> SAM, replacing username with the admin username. Select the 2nd option to enable the account and enter q and y to exit and save the account. You can verify it has been unlocked by running chntpw -l SAM again. If it hasn't it may be because the partition has been mounted as read-only.

Once the administrator account has been enabled, boot into Windows. Sign in to the administrator account and follow the steps above to remove the Ngc folder.
```
- Just navigate the `Ngc` folder and shift-del everything then reboot

# Block wifi ssid
```
netsh wlan show filters
netsh wlan add filter permission=block ssid="Hello_world" networktype=infrastructure
netsh wlan delete filter permission=block ssid="Fios-AHEPF" networktype=infrastructure
```

## Block all with approval list
```
netsh wlan add filter permission=denyall networktype=infrastructure
netsh wlan add filter permission=allow ssid="Fishy NNetwork" networktype=infrastructure
```

# Disable video preview in bing
- First re-enable the `Block` option for media autoplay through [edge://flages](edge://flags)
![image](https://github.com/user-attachments/assets/c0972294-66f1-4b37-b2e5-deac037a19b3)
- In edge browser, go to `Settings` -> `Cookies and Site Permissions` -> `Media Autoplay`, then set it with `Block`
  - Unfortunately, the group policy for this only set with `Limit` for disabled, which does not stop previewing the video in Bing search.

# Disable `Mobile Hotspot` so they can't bypass with unmanaged machine (install proxy to defeat the firewalla)
```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\PolicyManager\current\device\Connectivity]
"AllowTethering"=dword:00000000

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\Network Connections]
"NC_ShowSharedAccessUI"=dword:00000000
```
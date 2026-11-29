# Requirements

Note: We will not be using **TWRP** as it is not currently supported (As of the current ColorOS version, fastboot is currently locked in their binaries), but maybe in the future.
* PC / Laptop
* Unlock Tool / MTK Client
* MTK Drivers

## MTK Drivers Installation

First off, we need to disable the Windows Driver Signature, so therefore we can install unsigned drivers to make Unlock Tool work properly and any other MTK Client Flasher. Although SP Flash Tool will not work for this, unless it's working for you, then maybe you could use that but this is the easiest way.

### Step 1: How To Disable Windows Driver Signature

This guide walks you through turning off driver signature verification on a Windows PC. Starting with Windows 7—and strictly enforced in Windows 8 and newer—the operating system blocks any drivers that lack a digital signature by default. Trying to install these triggers a "Windows can't verify the publisher of this driver software" error. However, an unsigned driver isn't automatically unsafe. If you need to install one manually using an executable installer or a setup information **(.inf)** file, you will first need to disable driver signature enforcement.

1. Navigate to Windows **Settings** by locating it through the Start Menu search function.

<img width="857" height="935" alt="Settings" src="https://github.com/user-attachments/assets/0eaed5b1-2819-4d44-bbb4-f86e090e69f7" />

2. Locate and select the **Update & Security** option, which appears as **Update & Recovery** depending on your Windows version.

<img width="306" height="499" alt="Windows Update" src="https://github.com/user-attachments/assets/605bf233-16aa-4d12-9032-6ee482ed0878" />

3. Navigate to the left-hand menu and select the **Recovery** tab.

<img width="1009" height="79" alt="Advanced options" src="https://github.com/user-attachments/assets/0c0933a9-d3a6-46e8-a4ce-8f729c2505ca" />
<img width="1019" height="394" alt="Recovery" src="https://github.com/user-attachments/assets/13e691a5-8414-4a5a-a74c-99b1c2dbefbd" />

4. Locate the **Advanced startup** heading and select the **Restart now** button.

<img width="1024" height="477" alt="Restart now" src="https://github.com/user-attachments/assets/30727f24-aa1d-4030-bec7-4aa04a1d6d5e" />

5. As an alternative method, access the **Start Menu**, select the **Power** icon, and depress the **Shift** key while clicking **Restart**, releasing the key once the reboot sequence initiates.

6. The system will reboot into the Windows Recovery Environment, recognizable by its blue background.

7. From the available options, select **Troubleshoot**.

8. Proceed by selecting **Advanced options** (listed as **Advanced setup** on certain Windows builds).

9. Choose **Startup Settings** from the advanced menu.

10. Click the **Restart** button to proceed.

11. Upon rebooting, select the **Disable driver signature enforcement** option by pressing the **7** key (or **F7**) on your keyboard, after which the system will automatically restart.

12. Following the reboot, you may proceed with installing unsigned drivers as normal; when Windows displays a security warning prompt, select **Install this driver software anyway** to complete the installation.

<img width="516" height="309" alt="Windows-Driver-Verification" src="https://github.com/user-attachments/assets/5f973aa0-cf01-4f1f-af57-a3b40d1dd783" />

***

### Step 2: Install MTK Drivers

1. MediaTek Device Drivers - https://www.mediafire.com/file/qhrldyrzhqc7dii/Mediatek_Driver_Auto_Installer_v1.1352%255B1%255D.rar/file

2. OPPO USB Drivers - https://oppousbdriver.com/wp-content/uploads/Oppo-USB-Driver-Setup-V3.2.1.1.zip

Voila, you have successfully installed the following drivers! You still need to restart your PC / Laptop after installing the drivers and you're ready for the next step.

***

### Step 3: Unlock Tool / MTK Client

Note: As of current time, unlocking the **Bootloader** using MTK Client is not possible with commands due to _restrictions of OPPO_. But it's possible with **Unlock Tool**.

Join this Telegram to get free trial of **Unlock Tool**: https://t.me/darstool_ramdisk (Currently the one that I'm using)
* Download their latest version of Dars Tool, as of I created this page their version is V5.8 and will be releasing V5.8.1 soon. Make sure to give a feddback to the admin so they know that you're supporting them, because they might stop producing free unlock tool.

<img width="418" height="540" alt="Forbidden Error" src="https://github.com/user-attachments/assets/0fbc3db9-8867-4f8d-9f01-eec35e6cdd01" />

Also there's a bug with it, and I will walk you through with it.
* Step 1: Search **Control Panel** and open it.

<img width="829" height="351" alt="ControlPanel" src="https://github.com/user-attachments/assets/0374ccb0-7dc6-4174-87fd-b6455377cd08" />

* Step 2: Select **Network and Internet** tab.

<img width="279" height="65" alt="NetworkandInternet" src="https://github.com/user-attachments/assets/640fb8bd-8686-42b6-9a40-d181ec49a79a" />

* Step 3: Select **Network and Sharing Center** tab.

<img width="582" height="59" alt="NetworkandSharingCenter" src="https://github.com/user-attachments/assets/13ab2510-f288-4f09-87e7-09241726d7f4" />

* Step 4: On your left tab, select **Change adapter settings**.

<img width="701" height="230" alt="ChangeAdapterSettings" src="https://github.com/user-attachments/assets/f7459d50-2e64-42af-892a-562a0d1ff145" />

* Step 5: Now that you're on the **Network Connections** panel. Right click your internet provider, then click **Properties**.

<img width="790" height="93" alt="NetworkConnections" src="https://github.com/user-attachments/assets/eaf52186-0f67-4a06-8721-90c37d928c74" />
<img width="419" height="281" alt="Properties" src="https://github.com/user-attachments/assets/d438e0c7-6b26-4b16-a7a2-d257f1176f35" />

* Step 6: Scroll down on the list, find the **Internet Protocol Version 6 (TCP/IPv6)**. Then uncheck it and press **OK**.

<img width="328" height="176" alt="CheckedIPv6" src="https://github.com/user-attachments/assets/9e3d5d31-d795-41a4-a48d-1a1a120cb711" />
<img width="346" height="323" alt="UncheckIPv6" src="https://github.com/user-attachments/assets/162e8bd2-df7b-4e4c-a0d7-586e41e200f1" />

**Note**: You may close the **panels** you have opened and let's proceed to the next step. Now open **DarsUnlocker** as **Administrator** or else it won't work.

<img width="780" height="398" alt="DarsAdminRun" src="https://github.com/user-attachments/assets/eac93634-3f14-4611-9f5a-f8ca61ee9864" />

* Step 7: Now enter the credentials.
* Username: aminebazouka
* Password: any password

* And then press **Login** button.

<img width="406" height="547" alt="UToolCredentials" src="https://github.com/user-attachments/assets/b5a96e93-dec4-4ed6-97a7-aed275405ded" />

You Have Successfully Opened Unlock Tool (Powerful Tool).

***

### Step 4: Backing Up Firmware using Unlock Tool

**Note**: Before we unlock our **Bootloader**, we must backup our **Firmware** first or else we will get stuck on soft bricked.

<img width="1920" height="1080" alt="Screenshot (560)" src="https://github.com/user-attachments/assets/032986ba-9107-4383-9909-7777dd3d6c3b" />

1. Now that Unlock Tool is working. Proceed to **MediaTek** tab.

<img width="1091" height="91" alt="MediaTek" src="https://github.com/user-attachments/assets/ac051ca9-fa7b-4107-ac9c-8f8198e84165" />

2. Click the **PRELOADER Auth**.

<img width="1433" height="608" alt="Preloader" src="https://github.com/user-attachments/assets/484a73e2-ce43-4f84-9efa-1cbbbf289e5f" />

3. In the **Selection**, select the **Oppo Realme V3** and hit **Select** button.

<img width="418" height="510" alt="OppoRealMeV3" src="https://github.com/user-attachments/assets/9a8b6945-5f1d-446b-8067-e298f7eff306" />

4. Now click **BOOT DEVICE**.

<img width="1436" height="308" alt="BootDevice" src="https://github.com/user-attachments/assets/915a55f2-8441-4f34-aa3c-7f2a56e5e20e" />

***

### Step 5: Power Off Device

**Note**: Now let's get to phone's doing. Power off your phone.

https://github.com/user-attachments/assets/fb5c81c4-0512-48c4-88d2-59aa1ba84be6

***

### Step 6: Connect Device

**Note**: And then get a working **USB Wire Connector**, or else it won't work. Ready your hand to trigger the volume up and down along with power button. Also make sure that the panel is working.

<img width="469" height="111" alt="Panel" src="https://github.com/user-attachments/assets/ea08ed26-c891-4ade-93ea-88e47fe14fb7" />

Here's a quick tutorial for buttons:
1. Hold the three buttons together before plugging.

https://github.com/user-attachments/assets/47327c08-81b1-459c-a218-a46c14946082

<img width="466" height="247" alt="Failed Handshake" src="https://github.com/user-attachments/assets/8db07525-e0ea-4a4d-8044-efaaa6039588" />

2. If it fails to handshake, that means you have to redo it by booting the device until your phone brand logo appears (OPPO). To redo it, unplug the wire, and you must hold all three buttons again until you boot into **Recovery Mode** and **Power Off** your phone once again.

https://github.com/user-attachments/assets/1f51bca0-0b27-4240-b1d1-18261bed2464

3. Now we must redo our thing again by pressing all buttons and then plugging our wire connector. And it should show this, and immediately release all buttons!

https://github.com/user-attachments/assets/7bcc4390-bd35-4be9-a5b9-1513363480c3

***

### Step 7: Backing Up Firmware Files

1. First, create a folder in your Desktop, name it whatever you want, but keep it simple and connected to your firmware's phone name. (eg. CPH2203_F.72)

<img width="1080" height="731" alt="Folder" src="https://github.com/user-attachments/assets/7c4a4370-1bf8-4427-aef2-c5881dc9362a" />

2. Next thing you gonna do is check the color blue thing to list all your firmware files.

<img width="1426" height="608" alt="Uncheck" src="https://github.com/user-attachments/assets/2fe2fee3-7870-4408-b37a-bbf22746a764" />
<img width="76" height="534" alt="Check" src="https://github.com/user-attachments/assets/904c46d7-a2b4-4030-8844-a316e9016530" />

3. Next, click the **READ BACK** button.

<img width="1423" height="162" alt="ReadBack" src="https://github.com/user-attachments/assets/5bcd0112-2348-425b-bcc1-3baee599c31a" />

4. Next, click **Scatter ROM**, not **Full Dump**.

<img width="724" height="213" alt="ScatterROM" src="https://github.com/user-attachments/assets/c016eae8-f103-4b6d-be21-219180a18682" />

5. Next, click **Select Folder** to start dumping your firmware's file.

<img width="967" height="553" alt="SelectFolder" src="https://github.com/user-attachments/assets/48b529b7-ea9b-4bda-b888-84f07353e151" />

6. Now it should start dumping your files and DO NOT TOUCH your wire, move your phone or else it might soft brick your phone.

<img width="477" height="804" alt="Dumping" src="https://github.com/user-attachments/assets/1ec79ec6-d155-4f11-aa23-aeda269b7a44" />

***

### Step 8: Unlocking Bootloader

**Note**: After backing up your **Firmware**, it's good to go if something goes wrong and flash it again when your phone goes soft brick.
1. Now let's unlock the bootloader by pressing the **PERM | UNLOCK BL**.

<img width="532" height="155" alt="PermaUnlockBootloader" src="https://github.com/user-attachments/assets/478b864d-0152-4a07-aeab-92d40ba018ba" />

2. Now we need to patch our **PATCH DM-VERIFY** in order to us to not go to into bootloops after unlocking bootloader.

<img width="483" height="136" alt="PatchDM" src="https://github.com/user-attachments/assets/09bd6b54-7a5a-4b52-84b3-f3be63ac8cc2" />
<img width="421" height="153" alt="PatchDMVerity" src="https://github.com/user-attachments/assets/72eb9151-3c6e-47c6-ba18-a979ffc29dcb" />

3. Now let's go to **FORMAT DATA** and format our data, since after unlocking bootloader, **Recovery Mode** buttons (Volume Down and Power Button) won't work due to bootloader's function of OPPO.

<img width="230" height="131" alt="FormatData" src="https://github.com/user-attachments/assets/18150ed1-4609-40e4-96a3-fc39afd02018" />

4. Select both **method 1** and **method 3** for _formatting our data_ to check if our **Recovery Mode** is working.

5. Also hit **Select** for each.

<img width="351" height="181" alt="Method1" src="https://github.com/user-attachments/assets/a1408e43-f058-4730-9b2b-37f18bc60e9b" />

and

<img width="352" height="171" alt="Method3" src="https://github.com/user-attachments/assets/097a46e2-c6e5-455e-aba7-8a44e332b17c" />

***

### Step 9: Booting / Testing For Issues

1. Now hit **REBOOT** button and unplug your device and power it on.

<img width="226" height="42" alt="REBOOT" src="https://github.com/user-attachments/assets/41ca2372-67e4-4a88-a3b7-fd5570095822" />

Now wait and test for issues.

2. As you can see, the phone boots and it goes to Recovery Mode to wipe the data and it did, and then it boots normally and it loops again to Recovery Mode to manually format the data again.

https://github.com/user-attachments/assets/9cc28762-a0e7-4077-a6d0-a52ad5d1e574

You Have Successfully Unlocked the **Bootloader**!

***

## How To Root

Now we will begin rooting our Oppo A94 (CPH2203)

### Step 1: Download Magisk APK

Your phone successfully booted and now get Magisk here their APK.

Magisk Official - https://github.com/topjohnwu/magisk

***

### Step 2: Patching boot.img

1. Once again connect your PC to your Phone and get the boot.img in the dumped folder you backed up (boot.img).

<img width="615" height="547" alt="boot" src="https://github.com/user-attachments/assets/359c913f-075c-429a-b323-641d25a5f2e2" />

2. Then place it in your phone.

<img width="707" height="307" alt="Oppo A94" src="https://github.com/user-attachments/assets/07168265-a248-4240-b9bb-6b120940de90" />

3. Now open Magisk and do this:

<img width="720" height="1280" alt="OpenMagisk" src="https://github.com/user-attachments/assets/b192948b-cdfb-4aa1-9a4e-d10cbc74352a" />

4. Click **Install**.

<img width="720" height="1280" alt="ClickPatchFirmware" src="https://github.com/user-attachments/assets/f60710ae-bdb8-491f-914f-a35fb69ba55f" />

5. Click **Patch firmware / image**.

<img width="720" height="1280" alt="SelectFromStorage" src="https://github.com/user-attachments/assets/9a7e3064-6634-4f1d-9df5-7beaba5dac83" />

6. **Select from storage** and hit **OK**.

<img width="720" height="1280" alt="SelectBoot" src="https://github.com/user-attachments/assets/38ad9654-ad34-4e88-8f34-4709a48ff1bf" />

7. Lastly, click your **boot.img**. After that, go to your PC and connect your phone again. And get the patched boot.img from Magisk.

<img width="776" height="120" alt="PatchedBootMagisk" src="https://github.com/user-attachments/assets/79eaf05c-9deb-4e8d-872b-97a738e77384" />

8. Create a new folder in your PC and place the patched boot.img from Magisk.

<img width="1080" height="734" alt="NewFolder" src="https://github.com/user-attachments/assets/f39bd2ee-3b17-498e-9caa-98c739456dbd" />

***

### Step 3: Replacing Stock boot.img

1. Now open unlock tool and power off your phone again and boot device in Unlock Tool. And also press all buttons and plug it into your phone and release immediate once it worked.

<img width="1436" height="308" alt="BootDevice" src="https://github.com/user-attachments/assets/fc4c38ae-0063-472e-8e78-0834fed07880" />

2. Now locate boot in Unlock Tool.

<img width="231" height="534" alt="LocateBoot" src="https://github.com/user-attachments/assets/8e8381a7-f8fc-4942-988f-9bf3603083d9" />

3. And **right click** it and click **Write**.

<img width="355" height="335" alt="Write" src="https://github.com/user-attachments/assets/b021e532-4c4a-4018-b7a9-03c8bc45eac4" />

4. Locate your patched boot.img and click **Open**.

<img width="667" height="143" alt="LocateBootImage" src="https://github.com/user-attachments/assets/02d5f9d4-cfcf-416b-94ba-202a7efde832" />

5. Now your phone is successfully rooted.

<img width="455" height="131" alt="SuccessfullyRooted" src="https://github.com/user-attachments/assets/b0c29c79-0705-4289-a84c-4ad2c04f7d3f" />

6. Once again, format data to make it fully function!

<img width="230" height="131" alt="FormatData" src="https://github.com/user-attachments/assets/d4bb83ce-f2c8-49de-bee3-fb7200430abf" />

<img width="351" height="181" alt="Method1" src="https://github.com/user-attachments/assets/900a54e3-ed23-48f3-aac2-269901bb897a" />

<img width="352" height="171" alt="Method3" src="https://github.com/user-attachments/assets/b6d89afe-43de-4c75-9653-ab9139faff64" />

7. And then **REBOOT** in Unlock Tool. That's it!

<img width="226" height="42" alt="REBOOT" src="https://github.com/user-attachments/assets/f9622e8f-aaed-4f1b-9f97-fc5649a80397" />

You Have Successfully Rooted Your Phone! Conrgats!
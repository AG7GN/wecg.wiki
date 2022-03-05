Version 20220304

This document describes how to access and operate WECG owned and managed remote nodes (stations). These stations all have a VNC server. You'll be using a browser on your local PC or tablet to access and control the VNC server on the remote node. Access to these remote nodes is controlled by using a client certificate issued by the WECG administrator. The administrator can revoke a certificate if needed, which will disallow a user from accessing the remote nodes.

# Installation

## Prerequisites

- A PC (Windows/Mac/Linux) or iPad. This is the client device. Other tablets may also work but have not been tested.
- The client device must have at least one of the following browsers installed: Firefox, Chrome, Edge, Safari.

## Client Certificate

1. Send an email message to __w7ecg.wecg@gmail.com__ and request a client certificate for VNC access. Include your call sign in the request.

1. Within a few days, you'll receive an email with a certificate bundle (`p12`) file. You can install this certificate bundle on any or all of your personal devices that you would use to access the remote nodes.

### Installing the Certificate on a Windows PC

1. Access your email on your PC and double-click the `p12` file attached to the message you received from the WECG administrator. Alternatively, you can save the attachment and then double click it in Windows Finder.

1. You'll be prompted to install the certificate:

	![Windows Cert Wizard1](images/win_cert1.jpg)
	
	Click __Next__.
	
1. The File Name field should already be populated:

	![Windows Cert Wizard2](images/win_cert2.jpg)
	
	Click __Next__.

1. Enter the *certificate bundle password*, which will be in the email message from the WECG administrator:

	![Windows Cert Wizard3](images/win_cert3.jpg)
	
	Click __Next__.
	
1. Select Certificate store (Automatic):

	![Windows Cert Wizard4](images/win_cert4.jpg)
	
	Click __Next__.

1. Finish the import:

	![Windows Cert Wizard5](images/win_cert5.jpg)
	
	Click __Finish__.
	
1. Accept the Security Warning:

	![Windows Cert Wizard6](images/win_cert6.jpg)
	
	Click __Yes__.
	
1. You should see this message:

	![Windows Cert Wizard7](images/win_cert7.jpg)
	
	Click __OK__.

### Testing the Certificate on a Windows PC

1. Open an Edge, Firefox or Chrome browser and enter 
[https://vnc.wecg.org](https://vnc.wecg.org) in the URL field. Press __ENTER__.
You'll be prompted to select a certificate:

	![Windows Cert Browser2](images/win_browser2.jpg)
	
	Select the certificate and click __OK__.
	
1. You should see the remote node menu:

	![Windows Cert Browser3](images/win_browser3.jpg)
	
	Click on the desired Remote Node
	
1. You'll be prompted for the *VNC password*, which will be in the email message from the WECG administrator:

	![Windows Cert Browser4](images/win_browser4.jpg)
	
	Enter the password and click __Send Credentials__.
	
	You should now see the remote desktop. Go to the [Operation](#operation) section for next steps.

### Installing the Certificate on a Mac

1. Access your email on your Mac and double-click the `p12` file attached to the message you received from the WECG administrator. Alternatively, you can save the attachment and then double click it in Mac Finder.

	![Cert email](images/cert_email.png)

1. Enter your keychain password when prompted:

	![Mac cert01](images/mac_cert01.png)
	
1. Enter the *certificate bundle password*, which will be in the email message from the WECG administrator: 

	![Mac cert02](images/mac_cert02.png)
	
1. The cert will appear like this in the __Keychain__ app:

	![Mac cert03](images/mac_cert03.png)
	
1. Double-click the certificate to show the certificate details:

	![Mac cert04](images/mac_cert04.png)
	
1.	Select the __>__ symbol to expand the __Trust__ section, then click the __When using this certificate__ dropdown box and select __Always Trust__ from the list.
	
	![Mac cert05](images/mac_cert05.png)
	
1. The __Trust__ section should now look like this:

	![Mac cert06](images/mac_cert06.png)

1. Enter your Keychain password when prompted:

	![Mac cert07](images/mac_cert07.png)

	Click __Update Settings__.
	
1. The certificate properties should now look like this:

	![Mac cert08](images/mac_cert08.png)
	
1. Click on the __>__ to the left of the cert to reveal the private key line:

	![Mac cert09](images/mac_cert09.png)
	
1. Double-click the private key line. This will display a window with 2 tabs. Select the __Access Control__ tab:

	![Mac cert10](images/mac_cert10.png)
	
1. Click __+__ and select the __Safari__ application from the Applications folder. Repeat for any other browsers you have installed on your Mac. When finished, it should look something like this depending on which browsers you've added:

	![Mac cert11](images/mac_cert11.png)

1. Click __Save Changes__ and enter your Mac password if prompted. Close the __Keychain__ application.

### Testing the Certificate on a Mac

1. Open a Safari, Edge, Firefox or Chrome browser (whatever you enabled in the previous step) and enter 
[http://vnc.wecg.org](https://vnc.wecg.org) in the URL field. Press __ENTER__.
You'll be prompted to select a certificate:

	![Mac Browser01](images/mac_browser01.png)
	
	Select the certificate and click __Continue__.
	
1. You should see the remote node menu:

	![Mac Browser02](images/mac_browser02.png)
	
	Click on the desired Remote Node.
	
1. If you're running Safari, you may be prompted again to select the certificate. Select it and click __Continue__. Other browsers don't prompt at this point in the process.

	![Mac Browser03](images/mac_browser03.png)

1. You'll be prompted for the *VNC password*, which will be in the email message from the WECG administrator:

	![Mac Browser04](images/mac_browser04.png)
	
	Enter the password and click __Send Credentials__.
	
	You should now see the remote desktop. Go to the [Operation](#operation) section for next steps.

### Installing the Certificate on a Linux PC

1. Open an email client and save the `p12` file from the email message, or use another method to get the `p12` file onto your Linux PC.

1. Open your Firefox browser. Firefox instructions are provided here, but the process for the Chrome browser is nearly identical.

1. Import the Certificate:

	- Open Firefox __Settings > Privacy & Security__
	- Scroll down to __Certificates__ and click __View Certificates__
	- Select the __Your Certificates__ tab
	- Click __Import...__
	- Locate and select the certificate you saved, click __OK__
	- Enter the *certificate bundle password*, which will be in the email message from the WECG administrator, then click __OK__

1. Close the Firefox __Settings__ tab

### Testing the Certificate on a Linux PC

1. Open a new tab and enter [http://vnc.wecg.org](https://vnc.wecg.org) in the URL field. Press __ENTER__.
1. You'll be prompted to use the certificate. Select it and click __OK__.
1. You should see the remote node menu. Click on the desired Remote Node.
1. You'll be prompted for the VNC password, which will be provided to you via email or text message:

	![Windows Cert Browser4](images/win_browser4.jpg)
	
	Enter the password and click __Send Credentials__.
	
	You should now see the remote desktop. Move on to the [Operations](#operations) section for next steps.

### Installing the Certificate on an iPad

1. Open the email message containing the certificate in your iPad's Mail app and tap on the attached `p12` file:

	![ipad cert01](images/ipad_cert01.PNG)

	If more than one device is listed, select __iPad__. This will download the certificate:
	
	![ipad cert02](images/ipad_cert02.PNG)
	
	Tap __Close__.

1. Open __Settings__ and tap __Profile Downloaded__:

	![ipad cert03](images/ipad_cert03.PNG)
	
1. This will open the __Install Profile__ window:

	![ipad cert04](images/ipad_cert04.PNG)

	Tap __Install__.
	
1. Enter your iPad's passcode when prompted:

	![ipad cert05](images/ipad_cert05.PNG)

1. You'll see a warning message about the profile not being signed. This is expected. 

	![ipad cert06](images/ipad_cert06.PNG)
	
	Tap __Install__.
	
1. Enter the *certificate bundle password*, which will be in the email message from the WECG administrator: 

	![ipad cert07](images/ipad_cert07.PNG)

	Tap __Next__.
	
	You should see this __Profile Installed__ window:
	
	![ipad cert08](images/ipad_cert08.PNG)

1. Back in __Settings__, you should see your certificate under __General > VPN & Device Management__:

	![ipad cert09](images/ipad_cert09.PNG)
	
### Testing the Certificate on an iPad

1. Open the __Safari__ app and go to [http://vnc.wecg.org](https://vnc.wecg.org). you;ll be prompted:

	![ipad browser01](images/ipad_browser01.PNG)

	Tap __Continue__ and you should see the WECG Remote Nodes menu. Note that if you have more than one certificate installed on your iPad, you'll have to select the certificate from a list.

# Operation

1. Open a browser and and enter 
[http://vnc.wecg.org](https://vnc.wecg.org) in the URL field. Press __ENTER__.
You'll be prompted to select a certificate. Select it and click __OK__ or __Continue__ or whatever your browser prompts you to do.

1. You'll be prompted for the *VNC password*, which will be in the email message from the WECG administrator:

	![Mac Browser04](images/mac_browser04.png)
	
	Enter the password and click __Send Credentials__.
	
1. You should now see the remote desktop. Resize your browser or make it full screen as desired. Note the tab on the left side of the browser. This tab allows you to control your VNC session. 
	
	![Operation01](images/operation01.png)
	
1. Click the tab on the left side of the browser:

	![Operation02](images/operation02.png)

1. The top item provides a way to send certain keystrokes to the remote computer. You should not need to use this with WECG remote nodes. Hover your mouse over each item to see what it does.

	![Operation03](images/operation03.png)

1. The next item down is the clipboard. If you need to copy/paste something from your PC/Mac/Linux PC to the remote node, paste it in this window. It will then be available in the clipboard of the remote node. Likewise, if you select some text in the remote node and copy it (Ctrl-C), it will appear in the VNC clipboard, where you can select/copy it and paste it into your PC/Mac/Linux host.

	![Operation04](images/operation04.png)

1. The third item (the gear icon) is for advanced settings and you shouldn't need to change anything there.

1. The bottom item terminates your VNC session.

	![Operation05](images/operation05.png)
	

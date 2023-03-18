Version 20230318

This document describes how to access and operate WECG owned and managed remote nodes (stations). These stations all have a VNC server. You'll be using a browser on your local PC or tablet to access and control the VNC server on the remote node. Access to these remote nodes is controlled by using a client certificate issued by the WECG administrator. The administrator can revoke a certificate if needed, which will disallow a user from accessing the remote nodes.

# Installation

## Prerequisites

- A computer (Windows/Mac/Linux) or iPad. This is the client device. Other tablets may also work but have not been tested.
- The client device must have at least one of the following browsers installed: Firefox, Chrome, Edge, Safari.

## Client Certificate

1. Send an email message to __w7ecg.wecg [at] gmail [dot] com__ and request a client certificate for VNC access. Include your call sign in the request.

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
	
1. You should see the remote node menu in your browser:

	![Windows Cert Browser3](images/novnc_webpage.png)
	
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
	
1. You should see the remote node menu in your browser:

	![Mac Browser02](images/novnc_webpage.png)
	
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
1. You should see the remote node menu. 

	![Linux browser](images/novnc_webpage.png)
	
	Click on the desired Remote Node.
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

## The NoVNC Interface

1. Open a browser and and enter 
[http://vnc.wecg.org](https://vnc.wecg.org) in the URL field. Press __ENTER__.
You'll be prompted to select a certificate (at least on the first attempt to connect to this web page). Select it and click __OK__ or __Continue__ or whatever your browser prompts you to do.

1. You'll be prompted for the *VNC password*, which will be in the email message from the WECG administrator:

	![Mac Browser04](images/mac_browser04.png)
	
	Enter the password and click __Send Credentials__.
	
	You may also be prompted to log into Windows. Use the *VNC password*.
	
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
	
## Fldigi, Flrig, Flmsg on sarwin1

One of the NoVNC hosts is __sarwin1__. This host is a Windows PC connected to an Icom IC-706MKIIG radio. This equipment is located in the SAR building. This host is typically used by the digital NCS for the WECG Sunday digital nets.

### Starting Fldigi, Flrig, Flmsg on sarwin1

NOTE: You may find that the previous user left these applications running.

There is a shortcut on the desktop called __Fldigi + Flrig + Flmsg__. Double-clicking it starts all 3 applications. Flrig controls the Icom IC-706MKIIG radio connected to this remote Windows PC. It allows you to change frequency and a very small number of other parameters on this radio.

![Operation06](images/operation06.png)

### Stopping Fldigi, Flrig, Flmsg

While the shortcut above starts all 3 applications, there's no shortcut to stop all 3 applications. When you've finished, close the apps as follows (the order does not matter). 

- Close __Flmsg__ by clicking __File > Exit__ or clicking the __X__ in the upper right corner of the application.
- Close __Fldigi__ by clicking __File > Exit__ or clicking the __X__ in the upper right corner of the application. This will also close __Flrig__.

### Changing frequency

&#x1F6D1; __*IMPORTANT!*__ Although the IC-706MKIIG supports HF, there is __NO HF antenna connected__ to it! NEVER set a frequency outside the VHF band on this radio either directly or via Flrig or Fldigi. If you transmit outside the VHF band, it could damage the radio.

There's usually no reason to change frequency from WECG's designated digital frequency of 145.020 MHz. However, you can change frequency in either Fldigi or Flrig. Changing it in either location will update the other application as well as change the radio.

The important thing to remember is that the frequency is displayed in __KHz__, not __MHz__! So `145.020 MHz` is displayed as `145020.000`. 

The most straightforward way to change the frequency (in either Fldigi or Flrig) is to click on the most significant digit in the currently displayed frequency (the `1` in `145020.000` for example), then type the frequency *in KHz* (so you'd type __1 4 5 0 2 0__), then press __Enter__. There are other frequency changing techniques as well. See the [Flrig documentation](http://www.w1hkj.com/flrig-help/#sOpControls) for more information.

This radio has 2 VFOs, __VFO A__ and __VFO B__. By default, __VFO A__ is active. To toggle between A and B, you can use the __VfoA__ or __VfoB__ or __A/B__ buttons in Flrig You'll notice that the frequency listed in __VFO B__ is not VHF (it's probably 51850.000 KHz), so you'll have to change it to a VHF frequency and change the modulation. To do this:

- Click __VfoB__
- Type the desired frequency *in KHz* (for example, *147560*) and press return 
- You'll notice the dropdown fields under the meter are now __FIXED__ and __USB__. In the dropdown that shows __USB__, select __FM__. The other dropdown should now show __NORMAL__.
- You are now ready to use __VFO B__.

Unless you are familiar with the IC-706MKIIG and Flrig, I recommend leaving the other Flrig settings as-is.

### Fldigi Operation

There are several macros just above the waterfall in Fldigi. These are set up to make operating the weekly nets easier for the the digital NCS and are also useful during drills and events.

The group of macros in green are specific to FSQ.

#### FSQ Macros

The [FSQ documenation](http://www.w1hkj.com/FldigiHelp/fsq_page.html) has instructions on how FSQ works and what various parts of the Fldigi FSQ screen are for.

__IMPORTANT:__ In FSQ, when you type a message in the blue pane or use a macro button to print text in the blue pane, that your cursor be located at the end of the text *before* your press __Enter__ to transmit the message. FSQ will only transmit up to the cursor location.

- FSQ

This macro puts FLDigi in FSQ mode. Once in FSQ mode, make sure that the __FSQ-ON__ and __ACTIVE__ buttons below the white pane are lit. click the __MON__ button to open the FSQ Monitor window. The monitor window allows you to see all received traffic as well as any "noise". This is handy for seeing traffic from weak stations that might not appear in the yellow pane. See the [FSQ documenation](http://www.w1hkj.com/FldigiHelp/fsq_page.html) for more information.

- Pre-Net 

Prints the following text in the blue pane:

	allcall wecg net will start @ 1800.  check in via winlink to w7ecg@winlink.org before 1800.  stand by, i'll call for fsq check-ins shortly.

Use this macro 5 to 10 minutes before the start of the net. Note that you have to press __Enter__ after clicking the __Pre-Net__ macro button in order to transmit this message.

- Net Start 1

Press this macro button at the start of the FSQ net.

This macro uses text from the __Op__ field in Fldigi:

![operation07](images/operation07.png)

If I type `steve, ag7gn` in the __Op__ field, then press the __Net Start 1__ macro button, this text appears in the blue pane:

	allcall welcome to the wecg fsq net.  this is steve, ag7gn.  i'll call for announcements around 1815. break
	
The macro pulls the `steve, ag7gn` text from the __Op__ field and inserts it into the macro text after `... this is`. If you leave the __Op__ field blank, it'll print:

	allcall welcome to the wecg fsq net.  this is .  i'll call for announcements around 1815. break

After pressing this macro button, make sure your cursor is located at the end of the message then press __Enter__ to transmit the message. 

- Net Start 2

Press this macro button just after sending the text from the __Net Start 1__ macro. This macro will print:

	allcall now accepting wecg check-ins until 1820.  send: w7ecg#your-first-name, your-location.
	
After pressing this macro button, make sure your cursor is located at the end of the message then press __Enter__ to transmit the message.

During quiet periods in the FSQ net, use this macro to remind operators that the net is open and accepting check-ins.

- Anncmnts

Press this macro button about half way through the net to ask for announcements from other operators. This macro will print:

	allcall stations with announcements for wecg net please come now.

After pressing this macro button, make sure your cursor is located at the end of the message then press __Enter__ to transmit the message.

- Ack Rcpt

This macro is rarely used during the weekly needs, but might more commonly be used during events or drills. You can use it to explicitly acknowledge a particular station. To use this macro, type the call sign of the intended recipient at the beginning of the line in the blue area, then click the __Ack Rcpt__ macro. You'll see something like this (where the call sign you entered at the beginning of the line is ag7gn, for example):

	ag7gn wecg acknowledges receipt of your message at 18:06
	
The macro will automatically insert the current time. After pressing this macro button, make sure your cursor is located at the end of the message then press __Enter__ to transmit the message.

- Net End

Use this macro to close the FSQ net. Like the __Net Start 1__ macrio, this macro will use the value you entered in the __Op__ field to close the net. So, if you entered `steve, ag7gn` in the __Op__ field, this macro will print:

	allcall wecg fsq net now closed at 18:19.  thanks for checking in.  stay tuned for wecg flmsg net on this frequency. steve, ag7gn clear.
	
This macro will automatically insert the current time. After pressing this macro button, make sure your cursor is located at the end of the message then press __Enter__ to transmit the message.

- Clear Freq

This macro alerts other hams that this frequency is in use. Running this macro will send:

	allcall please keep this frequency clear for wecg net.
	
After pressing this macro button, make sure your cursor is located at the end of the message then press __Enter__ to transmit the message.	

### Flmsg Operation

When both applications are running, Flmsg communicates with Fldigi to coordinate the mode and Fldigi will pass the decoded traffic to Flmsg for display. For convenience, open the __Received Messages__ window so you can see a list of the forms that Fldigi has successfully decoded and presented to Flmsg. To open this window, in Flmsg click __Utilities > Received Msgs__.

WECG has standardized on using the __MFSK128__ mode to pass Flmsg forms.

#### FLmsg/MFSK128 Macros

The macros in red are for handling MFSK128 traffic and are used during the Flmsg net.

- MFSK128

This macro puts FLDigi in MFSK128 mode. Note that like FSQ, you can type messages in the blue pane, but unlike FSQ, simply hitting __Enter__ will not transmit the message. That is what the remaining macro buttons are for.

- Ack Rcpt &#9654;&#124;

This macro will retrieve the value in the __Call__ field in Fldigi and insert it into the text. You would use this upon successfully receiving an Flmsg form (success means the received form appears in the Flmsg Received Messages window). So say that I as digital NCS successfully receive an Flmsg form from `AG7GN`. I would enter `AG7GN` in the __Call__ field, then press the __Ack Rcpt &#9654;|__ macro. Pressing the macro will immediately transmit the following text:

	AG7GN de W7ECG: WECG acknowledges receipt of your flmsg traffic at 12:50.

	W7ECG monitoring
	
The macro automatically inserts the current time. Unlike FSQ, you do not press __Enter__ after pressing this macro button. The text is transmitted as soon as you press the macro button.

- FAILED1 &#9654;&#124;

If an Flmsg form was sent but Fldigi could not decode it (and so it was not received in the Flmsg Received Messages window), enter the sender's call sign in the Fldigi __Call__ field, then click this macro. For example, if I enter `AG7GN` in the __Call__ field and press the macro button, this message will be transmitted (macro automatically inserts the time):

	AG7GN de W7ECG

	!!!!!!!! MESSAGE NOT RECEIVED at 18:32
	!!!!!!!! Please Resend

	W7ECG monitoring

This should prompt the sender to try again.

- FAILED2 &#9654;&#124;

If the sender attempts a second time to send an Flmsg form but again Fldigi could not decode it (and so it was not received in the Flmsg Received Messages window), enter the sender's call sign in the Fldigi __Call__ field, then click this macro. For example, if I enter `AG7GN` in the __Call__ field and press the macro button, this message will be transmitted (macro automatically inserts the time):

	AG7GN de W7ECG

	!!!!!!!! 2nd TRY - MESSAGE NOT RECEIVED at 18:34

	PLEASE CONTACT NCS VIA VOICE FOR INSTRUCTIONS

	W7ECG monitoring

This should prompt the sender contact the voice NCS for instructions.

- Standby &#9654;&#124;

Use this macro to make the intended recipient aware that you (as NCS) are about send them Flmsg traffic. As with the other red macros, enter the intended recipient's call sign in the __Call__ field before you run this macro.

Example:

	AG7GN de W7ECG: Stand by for flmsg traffic.

- TX de me &#9654;&#124;

This macro will simply transmit whatever you have typed into the blue pane. Enter your text in the blue pane. It is usually not used during the weekly net. The first line should be __*intended recipient's call*:__.  Add some empty lines (press __Enter__) before and after your text so the recipient has an easier time picking your message out from any noise in the their receive (yellow) pane.

Example:

	AG7GN:

	Hello from Steve

This is what will be transmitted:

	AG7GN:

	Hello from Steve

	de W7ECG k

- Clear Freq &#9654;&#124;

This macro alerts other hams that this frequency is in use. Running this macro will send:

	ALLCALL de W7ECG: Please keep this frequency clear for net traffic.

# Net Operation

As network control operator, you have wide latitude with regards to how you run the WECG digital nets. The overview described here is one way to do it that leverages the Fldigi macros described earlier.

## FSQ Net

1. Connect to the `sarwin1` computer as described above and start `Fldigi + Flrig + Flmsg`. This will open Flmsg, but Flmsg isn't used for the FSQ net. Ignore the Flmsg window for now - don't close it.

1. Make sure the frequency is set to __145020.000 KHz__. Remember to always enter the frequency in KHz in either Fldigi or Flrig. 

1. Click the __FSQ__ macro button.

1. Click the __MON__ button under the FSQ Heard List (Fldigi white pane). This will open the FSQ Monitor window. 
	
	Also make sure that:
 
	- The __FSQ-ON__ and __ACTIVE__ buttons are On (have yellow "lights").
	- The waterfall is centered on 1500 Hz.

1. Open the `notepad` app (enter `notepad` in the Windows search field to locate it) and position the `notepad` window as desired. In `notepad`, add 2 lines like this:

		allcall welcome
		allcall welcome

1. Enter your `name, callsign` in the __Op__ field at the top of Fldigi so that the FSQ macros can use it.  Enter in lower case (the convention for FSQ) like this:

		steve, ag7gn

1. __~17:50-17:55__ Announce the Net

	Click the __Pre-Net__ macro button, make sure your cursor is at the end of the text in the blue pane, then press __Enter__.
	
1. __18:00__ Start the Net

	Click the __Net Start1__ macro button. Note that your `name, callsign` has been inserted into the macro text in the blue pane. Make sure your cursor is at the end of the text in the blue pane, then press __Enter__.
	
1. __18:00+__ Start the Net

	Immediately after the __Net Start1__ macro text is transmitted, click the __Net Start2__ macro button. Make sure your cursor is at the end of the text in the blue pane, then press __Enter__.
	
1. Monitor received traffic as participants check in. 

	- As they check in, add their names or call signs at the end of the first `allcall welcome` line. Once you have 3 or 4 check-ins, the line will look something like this:

			allcall welcome ag7gn,ae7uq,kf7vol
	
		or
	
			allcall welcome steve,jim,andy
	
	- Wait for a lull in the traffic, then copy that line from `notepad` and paste it into Fldigi's blue pane, make sure your cursor is at the end of the text in the blue pane, then press __Enter__.
	
	- Repeat this process on the second `allcall welcome` line as more check-ins arrive. Add additional `allcall welcome` lines as needed.

1. __18:05+__ Reminder to check in

	During a lull in the traffic, click the __Net Start2__ macro button, make sure your cursor is at the end of the text in the blue pane, then press __Enter__.
	
1. __~18:15__ Ask for announcements

	Click the __Anncmnts__ macro button, make sure your cursor is at the end of the text in the blue pane, then press __Enter__. If there isn't much traffic, you may choose to ask for announcements sooner rather than later.
	
1. __~18:19__ End the Net

	Click the __Net End__ macro button, make sure your cursor is at the end of the text in the blue pane, then press __Enter__. If it's a slow night, you may choose to close the net before 18:20.

1. Update the check-in spreadsheet

1. Close `notepad`


## Flmsg Net

Coordinate with the voice net control operator before the net starts (via repeater, phone call, email, etc) as to how you both know when a digital message has been acknowledged.  See the FAQ below for more information about this.

1. Click the __MFSK128__ macro button.

1. In Flmsg, update the Date and Time in the ICS213 W7ECG-ClosingComments.213 form that is automatically loaded when Flmsg starts. 

	- Do this by clicking the __...__ buttons near those fields. Also change the __App'd__ field to your name and callsign.
	- Save the modified form in Flmsg: __File > Save__

1. In Flmsg, open the __Received Msgs__ window.

	- Click __Utilities > Received Msgs__.
	- Position the window as desired. A list of the messages that Fldigi successfully decoded and passed to Flmsg will appear in this window.
	
1. Wait for the voice network control operator to start the net and ask for digital traffic.

1. Monitor and acknowledge received traffic

	- Monitor the yellow pane in Fldigi for incoming traffic. 

	- Once the message has been received, the name of the file containing the sender's message will appear in the Flmsg __Received Msgs__ window. When it appears in the window, enter the sender's callsign in ALL CAPS the __Call__ field in Fldigi, then click the __Ack Rcpt &#9654;&#124;__ macro button. The acknowledgment is transmitted immediately. No need to hit __Enter__.
	
	- If the message appears to complete in the Fldigi yellow pane but did not appear in the Flmsg __Received Msgs__ window, enter the sender's callsign in ALL CAPS the __Call__ field in Fldigi, then click the __FAILED1 &#9654;&#124;__ macro button. A message requesting the sender to try again is transmitted immediately. No need to hit __Enter__.
	
	- If the second attempt succeeds, click the __Ack Rcpt &#9654;&#124;__ macro button.
	
	- If the second attempt fails, click the __FAILED2 &#9654;&#124;__ macro button, notify the voice NCO if necessary (on the repeater) and then await instructions from the voice NCO.
	
1. If you want to send a custom message, simply type your message in Fldigi's blue pane, then click the __TX de me &#9654;&#124;__ macro button. In the text of your message, be sure to address your message to a particular call sign or __ALLCALL__ if it's intended for everyone.

1. Wait for the voice NCO to close the Net

1. Update the check-in spreadsheet

1. Close Flmsg, and Fldigi (closing Fldigi will automatically close Flrig).

# Troubleshooting

## 400 Bad Request No required SSL certificate was sent

In the [WECG VNC web page](https://vnc.wecg.org), after you've clicked the link to go to your desired destination, your browser might return a __400 Bad Request No required SSL certificate was sent__ error message. This means that your browser can't find the certificate you installed in the __Installing the Certificate...__ steps above. This might happen after an OS or browser software update (although it is rare). The fix is to simply reinstall your client certificate using the steps described above.

## Mouse pointer is invisible or just a 'dot'

The mouse pointer in __sarwin1__ might be a 'dot' that's hard to see when you first log in. This is a quirk of the NoVNC software in Windows. Move your mouse down until the dot is over the Windows task bar.  The pointer should return to normal and work normally after that.

## Flrig produces "Transceiver not opening" error

You might see this error upon launching the Fldigi+Flrig+Flmsg desktop shortcut. This error sometimes happens after a Windows OS update. To fix:

1. Click __OK__ to close the error window, but leave Flrig and the other FL apps open.
1. Open the Windows Device Manager (type *Device Manager* in the search field in Windows task bar).
1. Locate __Ports (COM & LPT)__ in the list and click it. You should see at least 3 COM ports as shown in this example:

![flrig_error1](images/flrig_error.png)

1. If you do not see the __USB Serial Port...__ COM port, then the power has been shut off to the IC-706MKIIG or the CI-V USB cable has been unplugged and someone will have to go on site and fix.
1. If you do see the __USB Serial Port...__ device, note/write down its COM port (usually COM6).
1. You should also see a serial port called __Silicon Labs CP210x...__ (usually on COM5). That port is used for PTT on the IC-706MKIIG. *Don't get these ports mixed up!* The __Silicon Labs CP210x...__ port can only be used for PTT and the __USB Serial Port...__ port can only be used for rig control.
1. Close the Windows Device Manager.
1. In Flrig, click __Config > Setup > Transceiver__.
1. Click the __Update__ button.
1. Select __COM6__ (or whatever port you noted from the earlier step for the __USB Serial Port...__ device) from the list.
1. Click the __Init__ button in Flrig. The __Configuration > Xcvr__ window should look like this:

![flrig_config1](images/flrig_config.png)

1. Close the Flrig __Configuration__ window (click __X__ in upper right), then click __File > Exit__ in Flrig, and close Fldigi and Flmsg.
1. Double-click the __Fldigi + Flrig + Flmsg__ desktop shortcut and verify all works as expected.

 


# FAQ

Q: If I'm voice NCS for the Sunday Flmsg net, how do I know if the digital NCS has received the Flmsg form a participant?

A: There are multiple ways to do this. 

1. If you have reasonable reception at home and can simultaneously monitor ChurchU and 145.020 and can see the MFSK128 ACKs from W7ECG on your home digital setup, you'll know that the digital NCS has acknowledged the traffic.

1. You can connect to __sarwin1__ as described above and monitor the activity of the digital NCS. More than one user can connect to a remote host at one time. Just be careful not to try to control the remote host while the digital NCS is operating.

1. You arrange with the digital NCS ahead of time for the digital NCS to announce on ChurchU that the ICS213 has been received.

In any case, you should coordinate with the digital NCS prior to the net so you're both on the same page as far as acknowledging digital traffic.

Q: I connected to __sarwin1__ and Fldigi, Flrig and Flmsg were already running. Do I have to close them and start again?

A: Occasionally the previous user will forget to close the apps. If these apps are running when you connect and all appears to be working, there's no need to close and re-open the apps.






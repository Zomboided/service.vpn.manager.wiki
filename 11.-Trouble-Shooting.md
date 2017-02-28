## Unsupported Platform Error
If you see "VPN Manager for OpenVPN is not currently supported on this hardware platform." then it most probably means you're trying to run this on an Android platform.  Stop trying, it doesn't work.


## OpenVPN Errors
This add-on relies on the openvpn executable being installed and working in order to function.

If you see an error message telling you "The OpenVPN executable isn't working" then the problem is just that.

It's really unlikely you'll see this on LibreELEC as the executable is packaged with the LibreELEC install.  If you see this on other Linux platforms then you need to revisit the [[Installation|01. Installation]] wiki page and use the command line to try and debug the problem.

If you're running Windows, then it's probably just that you failed to check the box which adds to the openvpn executable to the path.  You can google all about Windows paths to fix this.

If you see an error message telling you "The OpenVPN executable isn't writing out a log.", then you most likely need to change the [[openvpn log file location|06.-Debug-Options#always-use-kodi-log-directory-for-openvpn-log]] in the Settings/Debug tab.


## Debugging VPN problems
If the connection to a VPN fails and the dialog box isn't helpful, then you have the ability to view the VPN log, either as part of the connection process or via the Debug tab on the settings menu.

You should start by googling the errors that you're seeing.  TLS errors are common and are usually related to problems with your network (e.g. [TLS negotiation error](https://openvpn.net/index.php/open-source/faq/79-client/253-tls-error-tls-key-negotiation-failed-to-occur-within-60-seconds-check-your-network-connectivity.html)).  Another easy thing to check would be your system time and date as one user commented that his time and date were (very) incorrectly set, causing certificate errors.

Some newer versions of LE have a bug which prevent connection with a certificate error when the certificate expires past 2038.  An example of this problem is documented [here](https://github.com/Zomboided/service.vpn.manager/issues/48#issuecomment-279220059).  This is not an add-on issue, this is a problem with the SSL libraries in combination with the certificate being used.  The fix is to use an older version of LE, (or get your provider to change their certificate...)

The next stage of debug, especially where you're using User Defined profiles is to call openvpn via the command line directly.  Navigate to the addon directory (for LibreELEC this is `/storage/.kodi/addons/service.vpn.manager/`), cd to the directory of the provider that you're using (e.g `UserDefined`)and you should see a bunch of .ovpn files.  You can open one of these in a text editor to see that it looks good, and you can try and use it directly using `openvpn <profile_name>.ovpn`.  This will eliminate the possibility that the add-on is doing something wrong and allow you to focus on problems with the .ovpn file.

For User Defined, if you find that the .ovpn files are bad - maybe a path or tag has resolved incorrectly - then you should edit the copy in the User Defined directory you uploaded them to (for LibreELEC this is `/storage/.kodi/userdata/addon_data/service.vpn.manager/UserDefined`).  Once you've done this, using the [[Reset .ovpn files|05.-Utilities-Options#reset-all-opvn-files-to-default]] option will clear the directory.  Attempting to validate a connection again will cause the files to be re-copied with any tags updated.  If you edit the copy in the `addons` path, this edit will be lost if the files are regenerated, or the add-on is upgraded.

**If you cannot connect to a provider with the User Defined option, then please don't raise an issue with this add-on (I'm not going to become your network administrator), take it up with your VPN provider.**


## Gathering Logs
If you have a problem that you want to get help with then it's likely you'll have to gather a Kodi log.  Debugging problems without a log is challenging and will likely mean you just don't get any help.

Switch on the [[debug option|06.-Debug-Options#enable-debug-just-for-vpn-manager]].  Reboot your Kodi box (this clears the log). And then recreate the issue you're seeing.  Once you've done this, you'll need to copy the log off of the Kodi box.

The location of the log will depend on the hardware and operating system you're using.  You can use google to work out where the log is located based on the hardware you're using.

Alternatively there's an option in the Settings/Debug tab to [[copy log files|06.-Debug-Options#copy-log-files]] onto a local source (e.g. network drive or USB key).  If you don't understand how to add a source, then you can use google to work that out too.

When you have the log, use a service such as pastebin and provide a link to it.


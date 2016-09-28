To install VPN Manager, either install my Kodi repository which allow the addon to auto update, or install the addon directly.  On some platforms you may also need to install openvpn as well.

## Repository Install
* Download the repository here : [Repository](https://github.com/Zomboided/repository.zomboided.plugins/releases/latest)
* Install it via Systems/Addons/Install from zip
* Then install VPN Manager via Systems/Addons/Install from repository/Zomboided Addon repository


## Direct Install
* Download the latest version here : [Addon](https://github.com/Zomboided/service.vpn.manager/releases/latest)
* Install it via System/Addons/Install from zip file.


## Installing openvpn
### LibreELEC and OpenELEC 5 and 7 onwards
LibreELEC and OpenELEC 5 and 7 come with openvpn already installed.  For these platforms, you just need to install the addon.

### OpenELEC 6
OE 6 removed the VPN executable so it needs to be added before it can be used.  Different people experienced different levels of success using the various methods to do this.  To avoid this general ball ache, I'd advise moving to a newer version or to LibreELEC, but if you want to persist with OE 6, here are the options :

* You can get openvpn from the unofficial openelec repo following the instructions [here](http://openelec.tv/forum/unofficial-openelec-addons/79148-openvpn-lrusak-repo)
* Or from the metalkettle repo, following the excellent instructions [here](http://seo-michael.co.uk/tutorial-how-to-install-vpn-for-openelec-on-kodi/)
* Or in the mentioned thread above [here](http://openelec.tv/forum/12-guides-tips-and-tricks/78044-how-to-set-up-a-vpn-using-brian-hornsby-openvpn-addon?start=15#152133)
* Or you can download the version that works for me [here](http://dl.dropboxusercontent.com/u/8983453/network.openvpn.zip)

To test your install, ssh into your OpenELEC box (I use putty.exe for Windows to do this). The user is "root" and the password is "openelec" on standard installs. At the prompt enter "openvpn". If you get a page full of options back, then you've got a working version of openvpn. If you get an error or illegal instruction reported then you've a version of openvpn that's not working. If you get command not found, then enter the full path of `/storage/.kodi/addons/network.openvpn/bin/openvpn`

I have no clue what the differences are between these versions or why they work on some platforms and OpenELEC builds but not others so I can't give any support. There's a discussion thread on these problems [here](http://openelec.tv/forum/12-guides-tips-and-tricks/78044-how-to-set-up-a-vpn-using-brian-hornsby-openvpn-addon) if you want more information 

If weird things are happening to your connections and previously you have been running other openvpn plugins, then you should check they're not conflicting with VPN Manager. Uninstall or disable them, and check that there are no openvpn connections happening in `/storage/.config/autostart.sh`

### Linux
In order to run on other Linux platforms, openvpn must be installed in /user/sbin and killall must also available. You'll need to work out how to fix this for your particular Linux install, but some of these commands below maybe helpful (such as for OSMC).  If you're unsure, go use google:

- `sudo apt-get update`
- `sudo apt-get install openvpn`
- `sudo apt-get install psmisc`

For all non LE/OE Linux platforms, sudo is also used with the openvpn and killall commands. If this is not required, there's a setting in Settings/Debug to force this off.

On all Linux platforms the openvpn log is always written to `/run` to minimize writes to the disk. If you see an error in the log which suggests openvpn was run but the log was not found, then it could be that you have issues with permissions on the /run directory. You can fix this by changing the permissions or you can use the option in Settings/Debug to force the openvpn log to be written to the Kodi log location.

If you have other software installed also controlling the VPN, this may cause a conflict.  You should decide if you want to manage the VPN outside of the Kodi environment or not.


### Windows
Download the install package from [openvpn.net](http://openvpn.net) and install it.  **You must keep the option checked to update the path**.

When you run Kodi, you must run it as administrator (otherwise updating the routing table will fail during VPN connection). 

If you have other software installed also controlling the VPN (including packages provided by your VPN provider), this may cause a conflict.  You should decide if you want to manage the VPN outside of the Kodi environment or not.
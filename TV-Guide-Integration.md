Integration with [TV Guide Fullscreen](http://forum.kodi.tv/showthread.php?tid=282157) has made it possible to use the add-on filtering and switch to the right VPN connection before a channel is played.


## Setting Up Add-on Filtering
Set up the [add-on filtering](https://github.com/Zomboided/service.vpn.manager/wiki/03.-Connection-Filtering#add-on-filtering) in VPN Manager and check that it's working by selecting the add-ons directly.  You should see the VPN connection change as the add-ons are used.

As with VPN filtering outside of the TV Guide, the VPN will only change if necessary.  Where an add-on can use multiple VPN connections, adding these add-ons to multiple filters will minimise the number of times that the VPN is changed (avoiding the delay that occurs when changing the VPN before the channel is switched).

You should avoid using [window ID filtering](https://github.com/Zomboided/service.vpn.manager/wiki/03.-Connection-Filtering#window-id-filtering) with the TV Guide windows as this may cause weird switching behaviour


## Setting Up the TV Guide
Go to the TV Guide settings VPN tab and check that both options are enabled.  These options will cause the VPN to switch before the channel is started; and that if there's no filter for a channel then the VPN in use when the TV Guide was started will be used instead.  To stop using VPN Manager with the TV Guide, turn these options off.

![](http://i805.photobucket.com/albums/yy334/mattedsmith/VPN%20Mgr/screenshot002_zps1c6icfr8.png)

## Using the TV Guide
It's as simple as selecting a channel to play (or using autoplay).  If the VPN connection needs to be changed then you'll see a set of notification boxes appear as normal.
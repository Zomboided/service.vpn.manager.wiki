## Futures

In no particular order:

* Allow user updating of preset VPNs (maybe...)
* User friendly (non command line) mapping of remote buttons to cycle
* Better behaviour following failure to detect country/ISP
* Better integration of User Defined with the wizard
* Kill switch.  Don't know how to do this universally yet.
* Fix IVPN 
* Add [Cactus VPN](https://www.cactusvpn.com/)
* Add [Unotelly](http://help.unotelly.com/support/solutions/articles/184300-openvpn-info-and-files-please-read-)

## Limitations

Currently don't know how to fix these things within the current Kodi architecture.  The work around for both is to manually cycle through the VPN connections using a button on your remote control/keyboard:

* VPN filtering only works for add-ons that display a window (e.g. a list of options or media).  Add-ons and scripts that have no window cannot be detected by VPN Manager and cannot switch to use an alternative location or connection.
* Similarly, VPN filtering will not work for media that is played directly.  This means that media marked as a favourite, or added to the library from an add-on that requires a VPN to work won't cause the connection to be switched.  For those that know or care, using a play monitor doesn't work as it's only triggered if play is successful (if it needs a VPN play won't start).
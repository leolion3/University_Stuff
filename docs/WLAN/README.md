<div class="u-hero">
  <span class="u-eyebrow">University of Bremen · Eduroam</span>
  <h1>Uni Wifi Setup</h1>
  <p class="u-lead">Manual <strong>eduroam</strong> Wi-Fi setup guides for macOS, Windows, Android, and Linux without third-party installers.</p>
  <div class="u-actions">
    <a class="u-pill" href="#macos">macOS</a>
    <a class="u-pill" href="#windows-11">Windows 11</a>
    <a class="u-pill" href="#windows-810">Windows 8/10</a>
    <a class="u-pill" href="#android">Android</a>
    <a class="u-pill" href="#manual-config">Manual Config</a>
  </div>
</div>

!!! warning "Use Your WLAN Password (NOT Your University Password)"
    You can get your WLAN password on the <a href="https://oracle-web.zfn.uni-bremen.de/secure/wlanpw" target="_blank" rel="noopener">Uni Bremen ZFN WLAN Password Portal</a> *(Link takes a while to load, Uni systems are slow af)*.

### Quick Reference & Downloads

| Setting | Value |
| :--- | :--- |
| **Network Name (SSID)** | `eduroam` |
| **Username / Identity** | `your_studip_name@uni-bremen.de` |
| **Anonymous Identity / Private Identifier** | `private-ca@uni-bremen.de` |
| **Authentication Server / Domain** | `radius.wlan.uni-bremen.de` |
| **Downloads** | <a href="https://raw.githubusercontent.com/leolion3/University_Stuff/master/docs/WLAN/data/eduroam-OS_X-Universitat_Bremen-eduroam_@uni-bremen.de.mobileconfig">macOS Configuration File (.mobileconfig)</a> · <a href="https://raw.githubusercontent.com/leolion3/University_Stuff/master/docs/WLAN/data/ub-private-eduroam-ca.pem">CA Certificate (.pem)</a> |

---

## MacOS

On MacOS (11+) the setup process is quite straightforward:

1. Download the [eduroam Configuration file](https://raw.githubusercontent.com/leolion3/University_Stuff/master/docs/WLAN/data/eduroam-OS_X-Universitat_Bremen-eduroam_@uni-bremen.de.mobileconfig).
2. Double click the file to install the wifi profile.
    - It will prompt you for your username and password, enter the full email address as the username and your WiFi password (**NOT** your university password!).
3. If prompted for setting up the anonymity setting, set the anonymous username to `private-ca@uni-bremen.de`.
4. If prompted for the authentication server, enter `radius.wlan.uni-bremen.de`.
5. Connect to the `eduroam` WiFi network.

---

## Windows 8/10

1. Open `Settings` and navigate to `Network & Internet > Wi-Fi`.
2. On the right, click on `Network and Sharing Center`.
3. Click on `Set up a new connection or network`.
4. Click on `Manually connect to a wireless network`.
5. Set the `Network name` to `eduroam`.
6. Set `Security type` to `WPA2-Enterprise`.
7. Click `Next` and then on `Change connection settings`.
8. Click on `Security`.
9. Set `Choose a network authentication protocol` to `Microsoft: EAP-TTLS`.
10. Click on `Settings` right next to it.
11. Set the `Enable identity privacy` from `anonymous` to `private-ca@uni-bremen.de`.
12. Set `Connect to these servers` to `radius.wlan.uni-bremen.de`.
13. Under `Client authentication` set `Select a non-EAP method for authentication` to `Microsoft CHAP Version 2 (MS-CHAP v2)`.
14. Exit by clicking `ok`.
15. Click on `Advanced settings`.
16. Tick the `Specify authentication mode` if it is unticked and set it to `User authentication`.
17. Click `Ok` and close all remaining windows.
18. Show the available Wifi networks and connect to `eduroam`.
19. When prompted, enter your uni email and wifi password and hit connect.

---

## Windows 11

*This guide uses Windows 11, it should be identical in other windows versions.*

### Configuring Eduroam as WPA2-Enterprise

1. Navigate to `Settings > Network and Internet > Wi-Fi > Manage known networks`.
2. Click on `Add Network`.
3. Set the `Network name` to `eduroam`.
4. Set the `Security Type` to `WPA2-Enterprise AES`.
5. Set the `EAP Method` to `EAP-TTLS`.
6. Set the `Authentication method` to `Microsoft CHAP Version 2 (MS-CHAP v2)`.
7. Set `Your private identifier` to `private-ca@uni-bremen.de` (\*).
8. Save the network.

!!! note "(*) If the private identifier option is not available"
    You need to click save, then while connecting to the network click on `Network Settings > Advanced Network Settings > Network Adapter Options`, then Double Click on the Wifi Adapter in the legacy Network Connections Menu and navigate to `Wireless Properties > Security` > Hit the `Settings` Button next to the `Network Authentication Method`. Check the `Enable identity privacy` option and enter `private-ca@uni-bremen.de` instead of `anonymous` and `radius.wlan.uni-bremen.de` under `Connect to these servers`. Save and exit, then log into the network again.
    
### Logging in

1. Open your available Wi-Fi networks.
2. Click on `eduroam` and connect.
3. Click the `yes` button if asked whether or not you think this is the right network.
4. In the `Username` field enter `your_studip_name@uni-bremen.de`.
5. In the `Password` field enter your WLAN password (**NOT** your University password), which you can get [Here](https://oracle-web.zfn.uni-bremen.de/secure/wlanpw) *(Link takes a while to load, Uni systems are slow af)*.
6. You're all connected! Well done!

!!! tip "Windows 11 Troubleshooting"
    - If required to enter a domain name on certain systems, enter `radius.wlan.uni-bremen.de`.
    - If the authentication method doesn't work, try `PEAP` with `MS-CHAPv2` *(Happens sometimes on Linux/Android)*.

---

## Android

### Install eduroam Certificate

1. Download the [eduroam certificate](https://raw.githubusercontent.com/leolion3/University_Stuff/master/docs/WLAN/data/ub-private-eduroam-ca.pem).
2. Go to `Settings` and search for `CA Certificate` *(Or anything like it)*.
3. Click on `Wi-Fi certificate` and select the downloaded file.

### Connect to Wi-Fi

1. Open Wi-Fi settings.
2. Select `eduroam` and connect.
3. Android will open the Network's security settings.
4. Expand the `View more settings` at the bottom.
5. Set the `EAP method` to `PEAP`.
6. Set the `Identity` to `your_studip_name@uni-bremen.de`.
7. Set the `Password` to your WLAN Password *(See above)*.
8. Set `CA certificate` to the certificate you installed.
9. Set the `Domain` to `radius.wlan.uni-bremen.de`.
10. Set the `Phase 2 authentication` to `MSCHAPV2`.
11. Set the `Anonymous identity` to `private-ca@uni-bremen.de`.
12. *Optional for further security:* Set the `MAC address type` to `Randomized MAC` *(Automatic on Android 9+)*.
13. Hit the `Connect` button.

!!! tip "Android Troubleshooting"
    - On some devices you might have to choose `TTLS` instead of `PEAP` in the `EAP Method`.
    - You might have to set `CA certificate` to `Use system certificates` *(or download the certificate manually)*.
    - You might have to set the `Online certificate status` to `Request status` or a different validation type.

---

## Manual Config

Get the [eduroam certificate here](https://raw.githubusercontent.com/leolion3/University_Stuff/master/docs/WLAN/data/ub-private-eduroam-ca.pem).

### Netctl profile

```bash
Description='Eduroam'
 Interface=<interface>
 Connection=wireless
 Security=wpa-configsection
 IP=dhcp
 ESSID=eduroam
 WPAConfigSection=(
  'ssid="eduroam"'
  'proto=RSN WPA'
  'key_mgmt=WPA-EAP'
  'eap=PEAP'
  'anonymous_identity="private-ca@uni-bremen.de"'
  'identity="<username>@uni-bremen.de"'
  'password="<yourwifipassword>"'
  'altsubject_match="DNS:radius.wlan.uni-bremen.de"'
  'phase2="auth=MSCHAPV2"'
  'scan_ssid=1'
  'group=CCMP TKIP'
  'ca_cert="/etc/ssl/certs/ub-private-eduroam-ca.pem"'
 )
```

### wpa\_supplicant.conf

```text
network={
        ssid="eduroam"
        key_mgmt=WPA-EAP
        anonymous_identity="private-ca@uni-bremen.de"
        eap=TTLS
        ca_cert="/etc/ssl/certs/ub-private-eduroam-ca.pem"
        altsubject_match="DNS:radius.wlan.uni-bremen.de"
        identity="<username>@uni-bremen.de"
        password="<yourwifipassword>"
        phase2="auth=MSCHAPV2"
}
```

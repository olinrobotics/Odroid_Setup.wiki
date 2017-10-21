## Picking Your Poison

When configuring WiFi on an ODROID, there are two routes you can go:

1. **Static IP**: I need to make sure the IP address doesn't change, because I'm going to be connecting to the ODROID from another computer, and I won't always have a screen connected to the ODROID to check its IP address.
2. **DHCP**: I don't care if the IP address changes every so often after restarting, I just want to get connected to WiFi ASAP!

Route 1 is more robust, but Route 2 is faster to get going and less error-prone. Both routes require the stuff in the Getting Started section, so complete that first and then skip to the applicable section for the rest of the setup process.

As a side note, the way that Olin's networking works is that devices on OLIN (WiFi or Ethernet) can ping and connect to any device on any of the other WiFi or hardwired networks. Devices on OLIN-GUEST or OLIN-ROBOTICS should be able to ping other devices on their network, but they cannot ping or initiate connections with devices on another network.

## Getting Started

1. Open up a Terminal window. **Note**: If you're logged in as `root`, you should drop the `sudo` prefix from all these commands (`sudo` stands for "superuser do" and `root` is already a superuser).

2. Install the prerequisite software (if you get a "Resource unavailable" message, try rebooting):

   ```bash
   sudo apt-get install wireless-tools wpasupplicant
   ```

3. Check that the ODROID recognizes the device and loads the proper driver. The following command should output some results (if it outputs nothing, then your ODROID probably doesn't see the WiFi card). Make a note of the number that appears after *wlan*. These instructions will be assuming it's *wlan0*, but if it's something else just use that number in place of *wlan0*.

   ```bash
   dmesg | grep wlan
   ```

4. Scan for available networks to make sure the device is functioning properly:

   ```bash
   sudo iwlist wlan0 scan
   ```

## Using a Static IP Address

Follow this section if you want to assign a static (i.e. unchanging, constant) IP address to your ODROID. Keep in mind that IP addresses are subnet-specific, meaning if you go to another location on campus that uses a different WiFi access point, you might have trouble getting your desired IP address and thus experience connectivity issues. This is not a confirmed phenomenon, so simply keep it in mind as a possible failure mode in case you start experiencing problems.

Before configuring the ODROID's static IP address, you'll need to find an unused IP address that you can use for it. You'll need to do this on **your laptop** before you can finish configuring the ODROID.

5. Connect **your laptop** to the network you want to connect the ODROID to (to follow along with this guide, that would be OLIN-ROBOTICS).

6. Open up a terminal and run the following command:

   ```bash
   ifconfig
   ```

7. Find the line starting with `inet addr:192.` or `inet addr:10.` (for example, `inet addr:192.168.34.242`). Make note of the first three numbers (separated by periods). Those are specific to the subnetwork ("subnet") you are on, and they'll need to match exactly on the ODROID.

8. Find an unused IP address by running `ping <first.three.numbers>.###`, where `<first.three.numbers>` gets replaced with the three numbers noted from Step 6 and the `###` gets replaced with some number between 2 and 255 (for example, `ping 192.168.32.55`). If your computer starts printing out lines every second or so saying it received a reply, pick a different end number (the `55` in the example) until you receive no reply (meaning no device is using that IP address and it's available for you to use).

9. Determine the gateway (the router's IP address) by running the following command. The IP address should be the number after `default via`.

   ```bash
   ip route | grep default
   ```

10. **Back on the ODROID**, configure the WiFi card by saving configuration information to `/etc/network/interfaces`. You'll need to substitute the unused IP address you found in Step 7 in for the `#####` after `address` and the gateway IP from Step 8 in for the `####` after `gateway`. (If you want to connect to a network other than OLIN-ROBOTICS, you'll also want to substitute in a different network name and WiFi password.)

    ```bash
    sudo echo -e "\nallow-hotplug wlan0 \niface wlan0 inet static \n\taddress ####\n\tgateway ####\n\tnetmask 255.255.255.0\n\twpa-ssid OLIN-ROBOTICS\n\twpa-psk R0B0TS-RULE" >> /etc/network/interfaces
    ```

11. Tell the ODROID to use Google's DNS servers to resolve domain names to IP addresses.

    ```bash
    sudo echo -e "\nnameserver 8.8.8.8\nnameserver 8.8.4.4\n" >> /etc/resolv.conf
    sudo echo -e "\nnameserver 8.8.8.8\nnameserver 8.8.4.4\n" >> /etc/resolvconf/resolv.conf.d/head
    ```

12. Restart your wireless:

    ```bash
    sudo ifdown wlan0 && sudo ifup wlan0
    ```

13. Give it about 10-20 seconds to reconnect to the WiFi.

14. Make sure you're connected by running `iwconfig`. This command should output something with `ESSID:OLIN-ROBOTICS` (or the name of your WiFi network, if not OLIN-ROBOTICS).

15. Check to see that you have the IP address you want by running `iwconfig` and looking for the section on wlan0. The second line should start with `inet addr:` followed by the IP address you chose in Step 7.

16. Try to ping the outside world:

    ```bash
    ping google.com
    ```

If Step 16 received a reply from Google, then you're set! If not, try restarting the ODROID and repeating Step 16. If you're still unable to ping any devices/servers outside Olin's network, find someone nearby to help or email kyle.combes@students.

## Using DHCP (Automatic IP Assignment)

DHCP stands for "Dynamic Host Configuration Protocol," and it is the method you should use if you don't care about the IP address potentially changing from time to time after a system reboot. As you can see, it requires fewer steps than the section above, and it'll *potentially* be more robust if you're changing WiFi access points, such as by walking around campus (this is unverified, though).

5. Configure the WiFi card by saving configuration information to `/etc/network/interfaces`. (If you want to connect to a network other than OLIN-ROBOTICS, just substitute in a different network name and WiFi password.)

   ```bash
   sudo echo -e "\nallow-hotplug wlan0 \niface wlan0 inet dhcp \n\twpa-ssid OLIN-ROBOTICS\n\twpa-psk R0B0TS-RULE" >> /etc/network/interfaces
   ```

6. Ask the WiFi router for an IP address to connect to the network:

   ```bash
   sudo dhclient -v -r wlan0
   ```

7. Tell the ODROID to use Google's DNS servers to resolve domain names to IP addresses.

    ```bash
    sudo echo -e "\nnameserver 8.8.8.8\nnameserver 8.8.4.4\n" >> /etc/resolv.conf
    sudo echo -e "\nnameserver 8.8.8.8\nnameserver 8.8.4.4\n" >> /etc/resolvconf/resolv.conf.d/head
    ```

8. Restart your wireless:

   ```bash
   sudo ifdown wlan0 && sudo ifup wlan0
   ```

9. Give it about 10-20 seconds to reconnect to the WiFi network.

10. Make sure you're connected by running `iwconfig`. This command should output something with `ESSID:OLIN-ROBOTICS` (or the name of your WiFi network, if not OLIN-ROBOTICS).

11. Check to see that you have an IP address by running `iwconfig` and looking for the section on wlan0. The second line should start with `inet addr:` followed by some IP address.

12. Try to ping the outside world:

    ```bash
    ping google.com
    ```

If Step 12 received a reply from Google, then you're set! If not, try restarting the ODROID and repeating Step 12. If you're still unable to ping any devices/servers outside Olin's network, find someone nearby to help or email kyle.combes@students.

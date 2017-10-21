The computer's hostname is the name of the computer on a network. In order for two computers (such as ODROIDs) to talk to each other over ROS, their hostnames (computer names) must be different. Even if you're not using ROS, it can be handy to change the hostname so that all your ODROIDs aren't called the default "odroid".

All of these commands need to run in the Terminal.

1. You can check the current hostname by running the `hostname` command.

2. Run the following command, replacing `<new_hostname>` with your desired hostname:

   ```bash
   sudo hostname <new_hostname>
   ```

2. Replace the old hostname with the new hostname in `/etc/hostname` by running the following:

   ```bash
   sudo nano /etc/hostname
   ```

3. Now rename all instances of the old hostname in `/etc/hosts`

   ```bash
   sudo nano /etc/hosts
   ```

Adapted from [this guide](https://www.cyberciti.biz/faq/ubuntu-change-hostname-command/).


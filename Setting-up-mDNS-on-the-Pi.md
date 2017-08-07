So you're an aspiring vision programmer and you want to pretend to be like those autonomous programmers by having a nice little URL to deploy to. This article will explain how to do that

# 1. Get terminal access to the Pi

## 3 options

1. SSH into the Pi

This requires that you know the IP address of the Pi


2. VNC into the Pi (not recommended)

3. Hook up the Pi to a monitor, keyboard, and mouse

This can be tricky if the Pi is mounted to the Robot

# 2. Type in the following commands

```
sudo apt-get update

sudo apt-get install avahi-daemon
```

The first one updates the package lists, not the actual system. Think of getting a store catalog and noticing that there are new versions of some perfumes or something.

The second one actually installs the mDNS provider, provided that it isn't already installed.

You do *not* need to restart the Pi for the mDNS to become active.

# 3. Change the URL of the Pi

Somehow edit the file `/etc/hosts`. A good way to do this is

```
sudo nano /etc/hosts
```

Change the last line to `pi-2502-frc` so it looks just like the URL for the roboRIO (`roboRIO-2502-frc`)

You *DO* need to restart the Pi for this to take effect.

# 4. Accessing the Pi

Now, wherever you would use the Pi's IP address, you can now use `pi-2502-frc.local`.



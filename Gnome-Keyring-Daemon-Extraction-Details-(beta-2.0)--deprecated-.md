# Deprecated
This research has been deprecated in favor of the original "needle" technique which supports a wider range of targets.

# Overview
The gnome-keyring-daemon is passed the user's password through stdin during login using the gnome gui. The password is stored inside of a "secure-memory" region where it is never properly removed/overwritten until the user logs out.

## Technical Details (gnome-keyring-daemon 3.18.3)
The password retrieval is done inside of [read_login_password()](https://github.com/GNOME/gnome-keyring/blob/1c83f5bf6d3fdb646d31d4ac4f0f38c8f5e1ac9d/daemon/gkd-main.c#L444). Here a "secure-memory" region is allocated using [egg_secure_alloc()](https://github.com/GNOME/gnome-keyring/blob/gnome-3-18/egg/egg-secure-memory.h#L77) which is a wrapper for [egg_secure_alloc_full()](https://github.com/GNOME/gnome-keyring/blob/gnome-3-18/egg/egg-secure-memory.c#L1018). The user password is then read into this memory region.

Next, a new memory region is allocated using [egg_secure_realloc()](https://github.com/GNOME/gnome-keyring/blob/gnome-3-18/egg/egg-secure-memory.h#L80) which is a wrapper for [egg_secure_realloc_full()](https://github.com/GNOME/gnome-keyring/blob/gnome-3-18/egg/egg-secure-memory.c#L1074).  Strncat is used to copy the user password from the first memory buffer into the second. A pointer to this final memory buffer is returned and stored inside of the global variable login_password inside of [main()](https://github.com/GNOME/gnome-keyring/blob/1c83f5bf6d3fdb646d31d4ac4f0f38c8f5e1ac9d/daemon/gkd-main.c#L1059). It is not until the process terminates (atexit()) that the memory buffer holding the user's password is cleared and overwritten with 0xaa's.

By using the known offset/address of login_password inside of the .bss section of popular gnome-keyring-daemon release builds, we can reliably and quickly PTRACE into the gnome-keyring-daemon for each logged in user and extract their cleartext password.

![IDA Snippet of gnome-keyring-daemon 3.18.3 login_password flow](https://i.imgur.com/hNInsk1.png)

## PIE compiled (ie 3.28.0.2)
The above method still works for release builds compiled as PIE - however instead of using the exact address of login_password we must calculate it's offset from the image base and determine this at compile time. Mimipenguin beta-2.0 currently supports this. See the target definition for version has the PIE flag enabled and uses an offset instead of an address [3.28.0.2 target](https://github.com/huntergregal/mimipenguin/blob/master/src/gnomeKeyring.c#L22)
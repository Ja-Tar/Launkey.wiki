> [!WARNING]
> Wiki is under construction!

# Windows

## Launchpad connection issues ("Launchpad not found" error)

Sometimes launchpad isn't detected (for example after disconnection), I don't know why, but you can try to:

1. install drivers from [Novation's website](https://downloads.novationmusic.com/novation/)
2. connect launchpad to another USB port
3. restart the PC with launchpad connected
4. reinstall drivers

# Linux

## Why running as root is needed?

Root is needed for `keyboard` library (used for shortcuts).

## Launchpad connection issues ("Launchpad not found" error)

1. Run app in terminal and see if any errors appear.
    ```console
    [user@linux dir]$ sudo launkey
    pygame 2.6.1 (SDL 2.28.4, Python 3.13.7)
    Hello from the pygame community. https://www.pygame.org/contribute.html
    Importing templates...
    ```

### ALSA conf error

```console
ALSA lib conf.c:4555:(snd_config_update_r) Cannot access file /usr/local/share/ alsa/alsa.conf
ALSA lib seq.c:935:(snd_seq_open_noupdate) Unknown SEQ default
```

If `pygame` can't find `alsa.conf` file, midi integration stops working.

1. check location of `alsa.conf` file
2. create directory for symlink     
    ```
    sudo mkdir /usr/local/share/alsa
    ```
3. symlink `alsa.conf` file inside created folder
    ```
    sudo ln -s <original loc here!!!> /usr/local/share/alsa/alsa.conf
    ```
4. rerun the app
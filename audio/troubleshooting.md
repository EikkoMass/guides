# Troubleshooting

## Bluetooth
### Codec auto-switching

Mostly happens when you open a program with access to your audio output and they forces 
from a high-quality codec (A2DP, LDAC) to a hands free voice (HSP, HFP), to fixes that you need to disable.


First make shure that is a wireplumber problem, this guide that will only fix this case.

Check if all you need are installed:
```
pacman -Q | grep -E 'pipewire|wireplumber|bluez|ldac'
```

Create the config folder to wireplumbler:
```
mkdir -p ~/.config/wireplumber/wireplumber.conf.d/
```

Create a new config file inside:
```
nano ~/.config/wireplumber/wireplumber.conf.d/51-disable-hfp.conf
```

Inside the config file, include the settings below:
```
wireplumber.settings = {
  bluetooth.autoswitch-to-headset-profile = false
}
```

...and restart your system audio services.

```
systemctl --user restart wireplumber pipewire pipewire-pulse
```

(restart the computer are recommended too).

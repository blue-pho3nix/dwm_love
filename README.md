# Kali DWM Love

I made scripts to install various DWM themes on Kali. <br>
These themes use LARBS: https://github.com/LukeSmithxyz/voidrice

> [!Note]
> I use VMware. The `.xprofile` file has settings that make copy paste possible in DWM.<br> 
> If you're using Virtualbox, you can remove `vmware-user` from `.xprofile`.  

## Changes I made to LARBS

- The default web browser is Chromium. This can still be opened with `MOD + w`
- I didn't install passmenu. So, you can change `MOD + D` to whatever you want.
- I added `Kick Ass tun0` to the statusbar on most themes. You can change this in `~/.local/bin/statusbar/sb-tun0`

--- 

## Some things you might want to know

### DWM Keybind Cheatsheet (Win + Alt)
> [!Note]
> Some peeps can't use the Win key on their keyboards, so I set up the config so you can use either Win or Alt for all keybindings.

#### Window Actions
| Action                   | Win                 | Alt                 |
| ------------------------ | ------------------- | ------------------- |
| Kill window              | Win + Q             | Alt + Q             |
| Toggle floating          | Win + Shift + Space | Alt + Shift + Space |
| Fullscreen toggle        | Win + F             | Alt + F             |
| Zoom (master)            | Win + Space         | Alt + Space         |
| Move focus (stack)       | Win + J / K         | Alt + J / K         |
| Push window in stack     | Win + Shift + J / K | Alt + Shift + J / K |
| Move window with mouse   | Win + LMB           | Alt + LMB           |
| Resize window with mouse | Win + RMB           | Alt + RMB           |

#### Layouts
| Layout                   | Win             | Alt             |
| ------------------------ | --------------- | --------------- |
| Tile                     | Win + T         | Alt + T         |
| Bstack                   | Win + Shift + T | Alt + Shift + T |
| Spiral                   | Win + Y         | Alt + Y         |
| Dwindle                  | Win + Shift + Y | Alt + Shift + Y |
| Deck                     | Win + U         | Alt + U         |
| Monocle                  | Win + Shift + U | Alt + Shift + U |
| Centered Master          | Win + I         | Alt + I         |
| Centered Floating Master | Win + Shift + I | Alt + Shift + I |

#### Gaps & Size
| Action                     | Win             | Alt             |
| -------------------------- | --------------- | --------------- |
| Increase gaps              | Win + Z         | Alt + Z         |
| Decrease gaps              | Win + X         | Alt + X         |
| Toggle gaps                | Win + A         | Alt + A         |
| Default gaps               | Win + Shift + A | Alt + Shift + A |
| Increase master size       | Win + M         | Alt + M         |
| Decrease master size       | Win + H         | Alt + H         |
| Increase number of masters | Win + O         | Alt + O         |
| Decrease master count      | Win + Shift + O | Alt + Shift + O |

#### Workspaces
| Action                         | Win             | Alt             |
| -------------------------------| --------------- | --------------- |
| View workspace (1–9)           | Win + #         | Alt + #         |
| Move window to workspace       | Win + Shift + # | Alt + Shift + # |
| View all workspaces            | Win + 0         | Alt + 0         |
| Move window to all workspaces  | Win + Shift + 0 | Alt + Shift + 0 |
| Previous workspace             | Win + G         | Alt + G         |
| Next workspace                 | Win + ;         | Alt + ;         |
| Shift window to prev workspace | Win + Shift + G | Alt + Shift + G |
| Shift window to next workspace | Win + Shift + ; | Alt + Shift + ; |

#### Open Apps
| Application           | Win             | Alt             |
| --------------------- | --------------- | --------------- |
| Dmenu                 | Win + D         | Alt + D         |
| Power Options         | Win + Return    | Alt + Return    |
| Terminal              | Win + Enter     | Alt + Enter     |
| Browser               | Win + W         | Alt + W         |
| Network (nmtui)       | Win + Shift + W | Alt + Shift + W |
| File manager (thunar) | Win + R         | Alt + R         |
| nvim                  | Win + N         | Alt + N         |

There are other mods you can mess with/change in `~/.local/src/dwm/config.h`

---

### You can [change the heart/fire icon](https://www.nerdfonts.com/cheat-sheet) in the status bar in `~/.local/src/dwm/config.h`.
1. After you make any changes run the following:
  ```
  cd ~/.local/src/dwm/
  sudo make clean install
  ```
2. Then, `MOD + backspace` `leave DMW`
3. Log back in.

---

### How do I change the background image? 
I made a `.config/wallpaper` directory... incase you wanna use it. <br>
Change the background image with the following command:
```
setbg /path/to/file
```
Also, if your background image breaks up... you can run:
```
setbg
```

---

### Where is my zshrc file?
- It's located at `~/.config/zsh/.zshrc`

---

### Why am I seeing rainbows?
Some programs are set to run as `<program> | lolcat`.  
You can remove programs or add them in your `.zshrc` file. Note: not all programs work well w/ lolcat.<br> 
This is what it looks like: 
```bash
lol() {
	if [ -t 1 ]; then
		"$@" | lolcat
	else
		"$@"
	fi
}

COMMANDS=(
    ls
    cat
    fastfetch
    find
    lf
    ps
    ip
    msfconsole
    mysql
    sqlmap
    gobuster
    ffuf
)

for COMMAND in "${COMMANDS[@]}"; do
    alias "${COMMAND}=lol ${COMMAND}"
    alias ".${COMMAND}=$(which ${COMMAND})"
done
```
Add or remove programs under `COMMANDS`.

> [!Note]
> If you have any questions, ask me on [Hack Smarter Discord](https://discord.gg/TujAjYXJjr) on the `#🍚⏐rice ` channel. <br>
> My name is `Blue Pho3nix`.

> [!Important]
> Enjoy! <3 <br>

---

## Themes 

### [Install Yuumi Art Revive](https://github.com/blue-pho3nix/dwm-love/tree/main/yuumi-art-revive)
> [!Note]
> Inspiration: https://github.com/xct/kali-clean

![](https://github.com/user-attachments/assets/5e024efe-70c2-4400-8dcb-d9c99d7fe71e)

---

### [Install Girl Armored Warrior](https://github.com/blue-pho3nix/dwm-love/tree/main/girl-armored-warrior)
![](https://github.com/user-attachments/assets/31ffc121-8ec6-43b9-95a7-43067a22c951)

--- 
### [Install Nefelibata](https://github.com/blue-pho3nix/dwm-love/blob/main/nefelibata)

![](https://github.com/user-attachments/assets/9e003639-499c-4f24-96b1-09027d007e84)
![](https://github.com/user-attachments/assets/042fbe54-d792-4ef8-aa6b-a29c83a33427)

### [Hellboy](https://github.com/blue-pho3nix/dwm-love/tree/main/hellboy)

Default background
![](https://github.com/user-attachments/assets/7b827d1b-5fc0-4265-aef2-b4c6617b422e)

Change background w/ `setbg ~/.config/wallpaper/0x0.webp`
![](https://github.com/user-attachments/assets/986ce656-7363-457d-abb1-f87a602fba3a)

---

## [!] Themes Under Construction [!]:
> making these compatible with terminator...
### [Black Borland](https://github.com/blue-pho3nix/dwm-love/tree/main/black-borland)
![image](https://github.com/user-attachments/assets/10538829-32da-47b0-8969-77167a429831)

### [Flower](https://github.com/blue-pho3nix/dwm-love/tree/main/flower)
![](https://github.com/user-attachments/assets/1862c7c2-e85b-4ee6-88fd-54590d3fef2e)

### [Ghost in the Shell](https://github.com/blue-pho3nix/dwm-love/tree/main/ghost-in-the-shell)

![image](https://github.com/user-attachments/assets/e4518448-6874-4a17-86a3-6054e51aa7e9)
![image](https://github.com/user-attachments/assets/e8949de7-1596-4ac4-931c-80fe6ad78e88)

### [Maleficent](https://github.com/blue-pho3nix/dwm-love/tree/main/maleficent)

![](https://github.com/user-attachments/assets/14b736ed-7976-4e1d-964f-76679003a447)

### [Source Target](https://github.com/blue-pho3nix/dwm-love/tree/main/source-target)

![image](https://github.com/user-attachments/assets/6a3edf70-e7ad-4ce8-9178-3926bea259cf)
![image](https://github.com/user-attachments/assets/4a4ba33b-f38f-4e29-a1dd-e0a1f4b3c323)




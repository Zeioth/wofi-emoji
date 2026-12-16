# wofi-emoji

Find an emoji by name and type it into the active Wayland window.

Type `grinning face` and choose 😀. [See the picker](https://i.imgur.com/8XiUoh6.png).

<details>
<summary><a name="installation"></a><b>Installation</b></summary>

Download the [wofi-emoji](https://github.com/Zeioth/wofi-emoji/raw/master/wofi-emoji) script and make it executable:
```sh
chmod +x path/to/wofi-emoji
```

</details>

<details>
<summary><a name="usage-with-sway"></a><b>Usage with Sway</b></summary>

Add a shortcut key in your [Sway](https://swaywm.org/) config:

```
# ~/.config/sway/config

bindsym Mod4+e exec path/to/wofi-emoji [wofi-arguments]
```

Replace `path/to/wofi-emoji` with the actual path to the script and `[wofi-arguments]` with any desired `wofi` arguments.

</details>

<details>
<summary><a name="usage-with-hyprland"></a><b>Usage with Hyprland</b></summary>

Add a shortcut key in your [Hyprland](https://wiki.hyprland.org/Configuring/Configuring-Hyprland/) config:

```
# ~/.config/hypr/hyprland.conf

bind = $mainMod, E, exec, path/to/wofi-emoji [wofi-arguments]
```

### Working Example:

```
bind = $mainMod, E, exec, ~/Build/wofi-emoji/wofi-emoji --matching multi-contains --insensitive
```

</details>

<details>
<summary><a name="credits"></a><b>Credits</b></summary>

* Original author: [dln](https://github.com/dln)
* Current maintainer: [Zeioth](https://github.com/Zeioth)
* Built on: [emojilib](https://github.com/muan/emojilib)

</details>

<details>
<summary><a name="support-the-project"></a><b>Support the Project</b></summary>

Star this repository and vote for the [AUR package](https://aur.archlinux.org/packages/wofi-emoji) to increase the visibility of the project.

</details>

<details>
<summary><a name="roadmap"></a><b>Roadmap</b></summary>

This project is community-driven. If you have a proposal, send a PR and I will review it.

</details>

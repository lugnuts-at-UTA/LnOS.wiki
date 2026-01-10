# LnOS Arch Edition Wiki

<p align="center">
  <img src="https://github.com/uta-lug-nuts/LnOS/blob/main/docs/images/Tux_with_toolbox.png?raw=true" width="50%" alt="tux with toolbox">
</p>

## Frequently Asked Questions

### How do I install LnOS Arch Edition?
Refer to the [Installation Guide](installation).

### How do I connect to the internet?
Refer to the [Network-Configuration](Network Configuration). If that fails, consult the [Arch Wiki](https://wiki.archlinux.org/title/Network_configuration).

<!-- ### How do I use Bluetooth?
Refer to the [Network Configuration](Configuration/networkconfigs). -->

### What desktop do I use?
Refer to the [FAQ](FAQ)

### How do i edit the wiki ?
* clone it locally
```bash
git clone https://github.com/lugnuts-at-UTA/LnOS.wiki.git

```

* make a branch 
```bash
git branch <branch-name-here>
```

* make changes locally 
* after changes, merge with master
```bash 
# assuming you're on your own branch
git fetch origin master 
git switch master
git merge <your-branch-name>
```

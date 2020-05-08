Welcome to the wiki wiki!

# grub

Le grub est le gestionnaire d'amorcage du système Linux. Il peut être configuré pour une meilleure utilisation.
Pour ceci il faut passer par 
```bash
sudo nano /etc/default/grub
```

Voici mes réglages \:

```bash
GRUB_DEFAULT=0
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=2
GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Debian`
GRUB_CMDLINE_LINUX_DEFAULT="systemd.legacy_systemd_cgroup_controller=1"
GRUB_CMDLINE_LINUX=""
```
Les trois premières lignes permmettent d'avoir un grub qui s'affiche quelques seconde (2) et pour lequel on peut stopper le boot au besoin pour choisir un nouveau mode de lancement.
J'ai également retiré "quiet splash", sans lequel j'ai accès à la log de boot plutôt qu'un splash screen peu verbeux. 

Après toute modif, 

```bash
update-grub
```

Pour plus de détails, https://doc.ubuntu-fr.org/tutoriel/grub2_parametrage_manuel

# mpv

mpv est un logiciel de lecture video puissant, épuré et hautement configurable.

```bash
sudo apt install mpv
```

Vous pouvez apporter quelques configurations dans le fichier /etc/mpv/mpv.conf


```
#reglage pour carte intel
hwdec=vaapi
save-position-on-quit

sub-font="Ubuntu Mono Regular"
sub-font-size=36
sub-color="#FFD700"
sub-border-color="#000000"

slang=fre,fr,eng,en
alang=eng,en,fre,fr
```

# terminator

Pour les amoureux de la ligne de commande, terminator est un must-have. Il permet notamment de diviser sa fenetre et basculer entre plusieurs terminaux avec les commande ctrl+shift+o (pour diviser horizontalement), ctrl+shift+e (pour diviser verticalement), ctrl+shift+n (pour 'avancer' d'un terminal), ctrl+shift+9 (pour 'reculer' d'un terminal),  ctrl+shift+x (pour maximiser/minimiser un terminal),  ctrl+shift+w (pour fermer un terminal).

![](https://github.com/thib1984/wiki/blob/master/terminator.png)


Ensuite un petit tour dans la configuration, permet d'ajuster les réglages. Ils sont accesibles depuis l'ihm mais on peut également y accéder via le ficher 

```
sudo nano ~/.config/terminator/config
```

```
[global_config]
  handle_size = 0
  inactive_color_offset = 0.5
  suppress_multiple_term_dialog = True
  tab_position = bottom
  window_state = maximise
[keybindings]
  full_screen = <Ctrl><Shift>F11
[layouts]
  [[default]]
    [[[child1]]]
      parent = window0
      type = Terminal
    [[[window0]]]
      parent = ""
      type = Window
[plugins]
[profiles]
  [[default]]
    background_darkness = 0.8
    background_type = transparent
    cursor_color = "#aaaaaa"
    icon_bell = False
    scrollback_lines = 2000
    scrollbar_position = hidden
    show_titlebar = False
  [[black]]
    cursor_color = "#aaaaaa"
    show_titlebar = False
  [[white]]
    background_color = "#ffffff"
    cursor_color = "#aaaaaa"
    foreground_color = "#000000"
    scrollback_lines = 2000
    scrollbar_position = hidden
    show_titlebar = False
```

# conky

![](https://github.com/thib1984/wiki/blob/master/conky.png)

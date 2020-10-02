
# grub

Le grub est le gestionnaire d'amorcage du système Linux. Il peut être configuré pour une meilleure optimisation vis à vis de votre utilisation.
Pour ceci il faut passer par l'édition d'un fichier
```bash
sudo nano /etc/default/grub
```

Voici mes réglages :

```bash
GRUB_DEFAULT=0
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=2
GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Debian`
GRUB_CMDLINE_LINUX_DEFAULT="systemd.legacy_systemd_cgroup_controller=1"
GRUB_CMDLINE_LINUX=""
```
- Les trois premières lignes permettent d'avoir un grub qui s'affiche quelques seconde (en l'occurence 2) et pour lequel on peut stopper le boot au besoin pour choisir un nouveau mode de lancement.
- J'ai également retiré l'option "quiet splash", retrai grâce auquel j'ai accès à la log de boot plutôt qu'un splash screen peu verbeux.

Après toute modification du fichier de configuration, il faut reconstruire l'amorceur de démarrage.

```bash
sudo update-grub
```

Pour plus de détails, https://doc.ubuntu-fr.org/tutoriel/grub2_parametrage_manuel

# mpv

mpv est un logiciel de lecture vidéo puissant, épuré et hautement configurable. Sous ubuntu, il s'installe via une simple ligne de commande.

```bash
sudo apt install mpv
```

Vous pouvez apporter quelques configurations dans le fichier /etc/mpv/mpv.conf

```
#reglage pour carte intel
hwdec=vaapi
save-position-on-quit

#reglage des sous titres jaune avec police ubuntu
sub-font="Ubuntu Mono Regular"
sub-font-size=36
sub-color="#FFD700"
sub-border-color="#000000"

#sous titre et audio par defaut
slang=fre,fr,eng,en
alang=eng,en,fre,fr

#dossier des captures
screenshot-directory=/home/itga9510/Images
```

# terminator

Pour les amoureux de la ligne de commande, terminator est un must-have. Il permet notamment de diviser sa fenêtre et basculer entre plusieurs terminaux avec les commande ctrl+shift+o (pour diviser horizontalement), ctrl+shift+e (pour diviser verticalement), ctrl+shift+n (pour 'avancer' d'un terminal), ctrl+shift+p (pour 'reculer' d'un terminal),  ctrl+shift+x (pour maximiser/minimiser un terminal),  ctrl+shift+w (pour fermer un terminal).

![](https://github.com/thib1984/wiki/blob/master/terminator.png)


Ensuite un petit tour dans la configuration, permet d'ajuster les réglages. Ils sont accesibles depuis l'ihm mais on peut également y accéder via le ficher

```
sudo nano ~/.config/terminator/config
```

Une fois n'est pas coutume, voici ma configuration, pour obtenir un terminal épuré, avec effet de transparence.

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

Conky, installable à partir de ```sudo apt install conky``` nous permet d'afficher sur le bureau un certain nombre d'informations directement sur le bureau. Comme d'habitude c'est hautement configurable. On peut afficher les processus en cours, l'utilisation de l'espace disque et beaucoup d'autres choses

Voici mon fichier ~/.conkyrc

```
conky.config = {
	update_interval = 1,
	cpu_avg_samples = 2,
	net_avg_samples = 2,
	out_to_console = false,
	override_utf8_locale = true,
	double_buffer = true,
	no_buffers = false,
	text_buffer_size = 32768,
	imlib_cache_size = 0,
	own_window = true,
	own_window_type = 'desktop',
	own_window_argb_visual = true,
	own_window_argb_value = 50,
	own_window_hints = 'undecorated,below,sticky,skip_taskbar,skip_pager',
	border_inner_margin = 5,
	border_outer_margin = 0,
	xinerama_head = 0,
	alignment = 'bottom_right',
	gap_x = 15,
	gap_y = 33,
	draw_shades = false,
	draw_outline = false,
	draw_borders = false,
	draw_graph_borders = false,
	use_xft = true,
	font = 'Ubuntu Mono:size=12',
	xftalpha = 0.8,
	uppercase = false,
	default_color = 'white',
	own_window_colour = '#000000',
	minimum_width = 700, minimum_height = 1030,
	alignment = 'top_right',
};

conky.text = [[
$color ${exec lsb_release -ds} - $sysname - $kernel - $machine - $nodename
${color #55aaff}Uptime:$color $uptime ${color lightgrey}${color #55aaff} Load:$color $loadavg${color lightgrey} ${color #55aaff}Temp:$color $color ${hwmon 1 temp 1} C°
${color grey}/ $color${fs_used /}/${fs_size /} $alignc  ${fs_bar 6 /}
${if_existing  /data/share/downloads/youtube}${color grey}nas $color${fs_used /data/share/downloads}/${fs_size  /data/share/downloads} $alignc   ${fs_bar 6  /data/share/downloads} $endif
${if_existing  /data/share/backup/BackupUbuntu}${color grey}nas_usb1 $color${fs_used /data/share/backup}/${fs_size  /data/share/backup} $alignc   ${fs_bar 6  /data/share/backup} $endif
${if_existing  /data/share/dd/FilmsHD}${color grey}nas_usb2 $color${fs_used /data/share/dd}/${fs_size  /data/share/dd} $alignc   ${fs_bar 6  /data/share/dd} $endif
${hr 2 }
${color #55aaff}CPU: $color${freq_g} GHz $alignc ${cpu cpu}% ${cpubar cpu}
${cpugraph 25,700 000000 ffffff}
${hr 2 }
${color #55aaff}MEM: $color $mem / $memmax  $alignc  $memperc% $membar
${memgraph 25,700 000000 ffffff}
${hr 2 }
${color #55aaff}SWAP: $color $swap / $swapmax $alignc  $swapperc% $swapbar
${hr 2 }
$processes processes
NAME             		${alignr} PID   CPU  MEM
${top name 1} $alignr ${top pid 1} ${top cpu 1} ${top mem 1}
${top name 2} $alignr ${top pid 2} ${top cpu 2} ${top mem 2}
${top name 3} $alignr ${top pid 3} ${top cpu 3} ${top mem 3}

${top_mem name 1} $alignr ${top_mem pid 1} ${top_mem cpu 1} ${top_mem mem 1}
${top_mem name 2} $alignr ${top_mem pid 2} ${top_mem cpu 2} ${top_mem mem 2}
${top_mem name 3} $alignr ${top_mem pid 3} ${top_mem cpu 3} ${top_mem mem 3}
${hr 2 }
ip int. wifi :  ${addr wlp0s20f3} ${alignr} ip ext. : ${exec curl -m 1 -s www.icanhazip.com}
ip int. eth :  ${addr enp0s31f6}
Down wifi: $color${downspeed wlp0s20f3}/s Total wifi: ${totaldown wlp0s20f3} ${alignr}Up wifi: ${upspeed wlp0s20f3}/s Total wifi: ${totalup wlp0s20f3}
${downspeedgraph wlp0s20f3 25,240 000000 ffffff} ${alignr}${upspeedgraph wlp0s20f3 25,240 000000 ffffff}$color
Down eth: $color${downspeed enp0s31f6}/s Total eth: ${totaldown enp0s31f6} ${alignr}Up eth: ${upspeed enp0s31f6}/s Total eth: ${totalup enp0s31f6}
${downspeedgraph enp0s31f6 25,240 000000 ffffff} ${alignr}${upspeedgraph enp0s31f6 25,240 000000 ffffff}$color
$color ${hr 2 }
$color${execi 30 tail -n5 /var/log/syslog | fold -w90}
#${color}${execi 30 tail -n12 /var/log/dpkg.log | fold -w150}
#${color}BOOT - FAIL
#${color1}${execi 30 cat /var/log/boot.log | grep fail }
$color ${hr 2 }
$color ${exec docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Status}}"}

]];
```

![](https://github.com/thib1984/wiki/blob/master/conky.png)


# tvsearch

Il est possible de consulter son programme tv directement depuis son terminal, via un alias. Il suffit d'installer le package libxml2-utils en pré-requis \:

```
function tvsearch () {  curl -s https://webnext.fr/templates/webnext_exclusive/views/includes/epg_cache/programme-tv-rss_$(date +"%d-%m-%Y").xml | sed 's/!\[CDATA\[/!\[CDATA\[NEW_LINE/g' | xmllint --xpath '//title/text()' - | sed 's/!\[CDATA\[NEW_LINE/\n/g' | sed "s/]]>//g"| awk -F "|" '{ print $2 "- " $1 "-" $3}' | sed 'y/áàâäçéèêëîïìôöóùúüñÂÀÄÇÉÈÊËÎÏÔÖÙÜÑ/aaaaceeeeiiiooouuunAAACEEEEIIOOUUN/'| tr '[:upper:]' '[:lower:]' | grep -v '^- ' | sort | grep -i "$1" | more ;  }
```

Quelques captures d'écran, des différentes utilisations possibles?

![](https://github.com/thib1984/wiki/blob/master/tvsearch_01.png)
![](https://github.com/thib1984/wiki/blob/master/tvsearch_02.png)
![](https://github.com/thib1984/wiki/blob/master/tvsearch_03.png)
![](https://github.com/thib1984/wiki/blob/master/tvsearch_04.png)

# todo

https://github.com/thib1984/todo

Avec ces scripts et les alias suivants :

```bash
#todo
#exemples d alias a adapter et ajouter dans votre bashrc
alias todolist='~/Scripts/todo/todolist.sh'
alias todolistnotag='todolist | grep -v "#"'
alias todoadd='~/Scripts/todo/todoadd.sh'
alias tododel='~/Scripts/todo/tododel.sh'
alias todotag='~/Scripts/todo/todotag.sh'
alias todountag='~/Scripts/todo/todountag.sh'
alias todolisttag='sed "s/ /\n/g" ~/.todo | grep "#" | sort | uniq'
alias todoclear='~/Scripts/todo/todoclear.sh'
alias tl='~/Scripts/todo/todolist.sh'
alias tln='todolist | grep -v "#"'
alias ta='~/Scripts/todo/todoadd.sh'
alias td='~/Scripts/todo/tododel.sh'
alias tt='~/Scripts/todo/todotag.sh'
alias tu='~/Scripts/todo/todountag.sh'
alias tlt='sed "s/ /\n/g" ~/.todo | grep "#" | sort | uniq'
alias tc='~/Scripts/todo/todoclear.sh'```
```

Voici une capture d'écran de quelques utilisations des scripts :

![](https://github.com/thib1984/wiki/blob/master/todo.png)

# meteo

Pouvoir afficher la meteo directement dans le terminal, ce n'est pas le rêve de tous? Ah bon? En tout cas, c'était un peu le mien. Bref c'est accessible par la commande suivante

```curl -s -H 'Accept-Language: fr' wttr.in/```
```curl -s -H 'Accept-Language: fr' wttr.in/Nantes```

ou directement dans un alias à ajouter dans votre .bashrc par exemple

```function meteo () { curl -s -H 'Accept-Language: fr' wttr.in/"$1" ; }```

puis jouer
```meteo``` ```meteo Grenoble```

Vous obtiendrez quelque chose comme ceci.

![](https://github.com/thib1984/wiki/blob/master/meteo.png)

# extensions gnome

Les extensions gnome permettent d'améliore l'expérience utilisateur de la distribution. Pour en ajouter/retirer/configurer, rendez-vous sur https://extensions.gnome.org/

Profitons-en pour installer ```sudo apt install gnome-tweaks```

Voici les extensions actuellement installées sur mon poste :

- https://extensions.gnome.org/extension/307/dash-to-dock/ : permet d'obtenir un dock à la mac pour la lancement des applications.
- https://extensions.gnome.org/extension/779/clipboard-indicator/ : gestionnaire de presse-papier
- https://extensions.gnome.org/extension/1417/hide-night-light-icon/ + https://extensions.gnome.org/extension/1276/night-light-slider/ : permet d'ajuster le mode nuit en cours de journée pour obtenir une meilleur luminosité
- https://extensions.gnome.org/extension/15/alternatetab/ : permet d'obtenir une previsualisation sur le alt-tab




# extensions chrome ou firefox

Comme pour gnome, les extensions des navigateurs internet optimisement l'expérience utilisateur :

- MyJDownloader Browser Extension : permet d'envoyer direcement les liens de téléchargement vers une instance jdownloader.
- Torrent Clipper : idem pour un gestionnaire de torrent
- Tampermonkey : permet l'utilisation de scripts
- uBlock Origin : bloqueur de publicité
- RaindropIO : gestionnaire de marque-pages in the cloud

# admin_all

Linux permet d'avoir la main sur l'administration de son poste. Personnellement, j'aime mettre à jour les différents composants de manière globale à la demande. Pour cela j'ai mis en place le script suivant :

```
#!/bin/bash
function mystep ()
{
  echo "$1"
  while true; do
      read -r -p "Do you wish to execute this step (y/n) " yn
      case $yn in
          [Yy]* ) eval "$1";break;;
          [Nn]* ) break;;
          * ) echo "Please answer yes or no.";;
      esac
  done;
}
echo "debut du script"
shopt -s expand_aliases
source ~/.aliashrc
# contenu du fichier .aliashrc
# alias dockerstop='docker stop $(docker ps -q)'
# alias dockerupdate='docker images | grep -v REPOSITORY | awk '\''{print $1":"$2}'\'' | xargs -L1 docker pull'
# alias dockerclear='docker system prune --volumes -f'
# alias ram_clear='sudo sysctl vm.drop_caches=3
mystep "sudo apt update"
mystep "sudo apt list --upgradable"
mystep "sudo apt upgrade"
mystep "sudo apt full-upgrade"
mystep "sudo apt autoremove"
mystep "sudo apt autoclean"
mystep "sudo snap refresh"
mystep "flatpak update"
mystep "dockerstop"
mystep "dockerupdate"
mystep "dockerclear"
mystep "ram_clear"
echo "fin du script"
```

# gnome legacy

J'apprécie ubuntu pour son côté communautaire et user-friendly, mais j'apprécie moins son visuel. Avec les commandes suivantes il est possible de retrouver un gnome legacy.

``` bash
 sudo apt install gnome-session gdm3
 #pour ubuntu 18.04
 sudo update-alternatives --config gdm3.css
 #pour la 20.04
 sudo update-alternatives --config gdm3-theme.gresource
 #choisir le css legacy - par exemple  /usr/share/gnome-shell/theme/gnome-shell.css
 sudo apt autoremove ubuntu-{session,settings}
 sudo apt install gnome-tweaks
 ```

 après reboot vous vous trouverez face à un gnome épuré des surcouches ubuntu


# zsh

:construction_worker:

# multisystem

Si vous avez une clé usb d'assez grande capacité sous la main, vous allez pouvoir utiliser multisystem pour installer plusieurs isos sur une seule et même clé USB. Au démarrage vous pourrez sélectionner un des isos puis utiliser ce dernier de manière classique. Cela permet d'avoir une petit trousse à outil sous la main.

![](https://github.com/thib1984/wiki/blob/master/multisystem.png)

# clonezilla

:construction_worker:

# chercher une application

:construction_worker:

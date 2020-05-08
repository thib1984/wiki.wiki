Welcome to the wiki wiki!

# Le grub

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
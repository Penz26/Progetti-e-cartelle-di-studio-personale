---
date: 2026-11-27
tags:
  - Linux
subject: Sistemi
module:
source:
---
# **Debian Based Systems**
>Quando un pacchetto viene installato attraverso il package manager della proprio distro assieme ai binari scarica anche le sue librerie (**DIPENDENZE**). 

>Queste librerie vengono installate sul sistema 


![[package_download]]

>Su AUR invece rifà la compilazione

>Per vedere le librerie (dipendenze) di un pacchetto:
```bash
ldd /usr/bin/ping
	linux-vdso.so.1 (0x00007f159bf03000)
	libcap.so.2 => /usr/lib/libcap.so.2 (0x00007f159be98000)
	libidn2.so.0 => /usr/lib/libidn2.so.0 (0x00007f159be75000)
	libc.so.6 => /usr/lib/libc.so.6 (0x00007f159bc00000)
	libunistring.so.5 => /usr/lib/libunistring.so.5 (0x00007f159ba08000)
	/lib64/ld-linux-x86-64.so.2 => /usr/lib64/ld-linux-x86-64.so.2 (0x00007f159bf05000)
```

>Per vedere **TUTTE** le dipendenze installate su un sistema e il loro percorso
```bash
ldconfig -p
```

>Variabile di envinronment per delle librerie:
```bash
LD_LIBRARY_PATH=/home/user/mylibs
```

>Configurazioni delle librerie:
```bash
/etc/ls.so.conf.d
```

---

>Per vedere i pacchetti installati sul sistema
```bash
dpkg -l
```

>Se si installano due versioni dello stesso pacchetto, debian permette di cambiare quale usare di default
```bash
sudo update-alternatives --display nomepacchetto
sudo update-alternatives --config java

#Questo comando cambia il link simbolico al file della liberia
```

Per vedere i pacchetti che installano questa libreria:
```bash
sudo dpkg -S /path/alla/libreria.so
```

---

# **RHEL based systems**

>Quando proviamo ad installare un pacchetto su sistemi che usano dnf e rpm i comandi cambiano ovviamente un po'

```bash
dnf install nome_pacchetto #aggiorna anche l'assieme delle repository

dnf check-update #aggiorna gli indici dei repository

dnf update (upgrade) #aggiorna il sistema e gli indici dei repository automaticamente

dnf remove nome_pacchetto

dnf reinstall nome_pacchetto

#I pacchetti vengono anche raggruppati in gruppi
# installando il gruppo ti scarica tutti i tool e programmi che ti potrebbero servire

dnf group list  #vedere la lista di gruppi

dnf group install nomegruppo  #installare un gruppo

dnf group info nomegruppo  #pacchetti contenuti nel gruppo
```


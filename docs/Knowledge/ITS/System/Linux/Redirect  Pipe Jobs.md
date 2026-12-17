---
date: 2026-12-11
tags:
  - Linux
subject: Sistemi
module: Shell Commands
source:
---
# Redirects e pipe:
```bash
echo "Ciao" > file.txt
echo "Manuel" >> file.txt

echo "Sdoppia" | sudo tee /etc/file2.txt #manda il file sia sul terminale che sul file (SOVRASCRIVENDO)
#Per evitare la sovrascrizione

echo "Sdoppia" | sudo tee -a /etc/file2.txt
```

>EOF:
```bash
cat > config <<EOF
contenuto del file
da scrivere dentro config
EOF
```

>Per EOF single line:
```bash
cat > config <<< riga unica
```

```bash
apt upgrade <<< $(printf "\n") #questo per esempio ci permette di dare invio quando chiede sse aggiornare tutto il sistema senza dover dare l'invio
fdisk /dev/sdX <<< $(printf "n\np\n\n\nw") #manda ad fdisk in input le lettere che gli vogliamo dare
```

>**xargs:** prende il risultato dello scorso comando e prende ogni riga e la trasforma in una stringa.
>Inoltre dopo questo comando possiamo invocare un altro comando
```bash
find /etc/ -iname `*.conf` | xargs ls -l
```

---
# Jobs

```bash
ping google.com
Ctrl + z (ferma il jon)
bg %1
fg %1

ps aux
```

>I processi hanno un valore di niceness che specifica quanta cpu possano occupare rispetto agli altri. Da -20 a +19
```bash
renice -n -15 -u manu #
renice -n -15 7 #per il PID 7
```
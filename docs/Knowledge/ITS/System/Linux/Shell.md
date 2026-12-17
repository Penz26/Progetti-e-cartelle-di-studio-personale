---
date: 2026-12-04
tags:
  - Bash
subject: Sistemi
module: Shell commands
source:
---
# **Variabili d'ambiente**
>Variabili usate per configurare qualsiasi cosa su Linux

Per vederle:
```bash
env
```

Per settarle:
```bash
nome = valore
```

Per settarle a livello globale:
```bash
export nome=valore
```
>Questo fa sì che anche delle shell figlie vedano tali variabili

Mentre per ereditarle verso l'alto usiamo:
```bash
#variabili.sh
mese=Dicembre
giorno=VENERDì

source variabili.sh
. variabili.sh
```

Per rimuovere delle variabili d'ambiente
```bash
unset nome
```

---
# **Settaggi bash**

Per modificare i settaggi della bash usiamo
```bash
set -o nome_settaggio

#Esempio 
#abilitando noclobber la shell non ci permetterà di fare la sovrascrittura di un file
set -o noclobber
```

Possiamo vedere anche altre opzioni più complete della bash usando
```bash
shopt
```

Per vedere il tipo di comando (alias, interno alla shell, )
```bash
type ls
#restituisce solitamente
`ls ha ls --color=auto come alias`

type man
`man è /usr/bin/man`
```

Per vedere gli alias settati:
```bash
alias
```

Per settare un alias (solo per l'attuale shell)
```bash
alias ls="ls -lah --color=auto"
```

Per unsettare un alias
```bash
unalias
```

---
# **Quoting in bash**

>Lo spazio in bash funge da "prossimo argomento di seguito"

Per esempio:
```bash
mkdir ciao mario
#creerebbe 2 cartelle ciao e mario

mkdir "ciao mario"
#crea una sola cartella

mkdir ciao\mario
#\ permette di non far enterpretare come expansio il prossimo carattere

touch "backup-$(date)"
#il $() espenda il valore di quello che c'è dentro le parentesi

touch `backup-$(date)`
#gli apici fanno l'expanding di tutto
```

Filtrare campi divisi in colonne stabilite:
```bash
#Nel file /etc/passwd i campi(fields) sono divisi da :
#specifichiamo il divisore con -d e i campi da stampare con -f
cut -d: -f1 /etc/passwd

cut -d: -f1,2 /etc/passwd

cut -d: -f3- /etc/passwd

cut -d: -f-3 /etc/passwd
```

```bash
#cambia le occorenze al massimo una volta per riga nel file
#salvando il file nuovo e quello vecchio in formato .bak
sed -i.bak `s/mario/luigi` nomefile.txt

#cambia TUTTE le occorrenze /g
sed -i.bak `s/mario/luigi/g` nomefile.txt
```

Creare archivi con tar
```bash
#creare un archivio tar
tar -cvf V2.tar V2

#per comprirmelo
tar -cvJ V2.tar.gz V2

#per estrarre un archivio tar
tar -xvf V2.tar.gz

#guardare dentro un file tar
tar -tf V2.tar
```
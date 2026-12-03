# Humanitats Digitals
<div class="centered">
	<p>Llenguatges de programació. Introducció a la interfície de línia d'ordres, Python i entorns de desenvolupament</p>
</div>

---

## Llenguatges de programació

Llenguatges informàtics per a que els ordinadors *facin el que els ordenem*

Poden ser:
- baix nivell ("a tocar del metall")
- alt nivell ("a tocar de l'humà")

---

## La interfície de línia d'ordres

*Command Line Interface* (CLI): la manera més directa per interactuar amb l'ordinador.
- Com? Amb ordres en forma de text
- On? Al terminal d'ordres (≠ GUI o interfície gràfica)

Qui hi ha a l'altra banda? El *shell*, l'intèrpret de les ordres que el sistema operatiu acaba executant.

----

### El terminal (1)

- Windows: `Windows` > `cmd`
  - ❗ Cal descarregar [Git](https://git-scm.com/) per a Windows per poder seguir la resta del tema
- MacOS: `Spotlight` > `Terminal`
- Linux: `Ctrl` + `alt` + `T`

Recurs: [Command Line Crash Course](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Environment_setup/Command_line)

----

### El terminal (2)

<img src="/media/HumDig07/terminalLinux.png" style="width: 70%;">

---

### Abans de continuar: l'arbre de fitxers de l'ordinador

<img src="/media/HumDig07/jerarquiaFitxers.png" style="width: 65%;">

----

### L'arbre de fitxers de l'ordinador

Els fitxers d'un ordinador estan ordenats jeràrquicament.
- D'un directori arrel (`root` o `/`) arrenca un arbre de directoris
- Un d'aquests directoris es diu `home` (o `~`)
  - Dins la `home` hi ha els directoris de cada usuari
    - `Escriptori`, `Baixades`, `Documents`, `Música`, etc.

----

#### Navegar un arbre de fitxers (1)

L'estructura arborescent permet localitzar qualsevol fitxer dins d'un ordinador sense ambigüitats.

Només cal indicar el *camí* (*path*) que cal recórrer fins a trobar-lo

----

#### Navegar un arbre de fitxers (2)

El camí per localitzar un fitxer en un ordinador pot ser:
- Absolut
  - començant l'itinerari des de l'arrel del sistema (`/`) i recorrent totes les carpetes
- Relatiu
  - començant la navegació des de la carpeta on ens trobem

----

#### Abans de continuar: recomanacions

- Res d'espais ni caràcters especials als noms de directori
  - idealment `camelCase` o `snake_case`
- Quan utilitzem el terminal intervindrem sobre els fitxers de la carpeta on ens trobem
  - podem navegar manualment fins la carpeta on vulguem treballar
  - o podem obrir directament la carpeta al terminal (botó dret ratolí > obre al Terminal)

---

### Provem-ho (1)

1. Obrim un terminal d'ordres
2. Teclegem `whoami` i premem `Enter`: què ens retorna?
3. Teclegem `pwd` i premem `Enter`: què ens retorna?

<img src="https://www.thatcompany.com/wp-content/uploads/2019/12/power.jpg" style="width: 60%;">

<span style="font-size: 0.3em;">Font: [That company](https://www.thatcompany.com/why-is-knowing-the-command-line-important)</span>

----

### Provem-ho (2)

Intentem navegar més endins de l'arbre de directoris

1. Teclegem `ls` i premem `Enter`
2. Naveguem cap a un dels directoris escrivint `cd <nomDirectori>` i prement `Enter`: el prompt haurà canviat
3. Naveguem un directori cap amunt amb `cd ..`
4. Sortim del terminal amb `exit`

----

### Per què m'hauria d'importar, tot això?

Perdre la por a la interfície de línia de comandes i tenir nocions de bash pot ser molt útil
- per minimitzar tasques repetitives
- per afrontar tasques massa pesades per una GUI

---

### Primers passos amb Bash (1)

Sintaxi bàsica:

`ordre -flags arguments # comentari`

----

### Primers passos amb Bash (2)

Navegació bàsica:
- `↑` i `↓` per recórrer l'historial
- `Tab` per completar noms de fitxers i directoris existents al directori on ens trobem (*case-sensitive*)
- `Ctrl` + `c` per *matar* processos

----

### Primers passos amb Bash (3)

Guia a CV > recursos > 07 llenguatges de programació

Recurs: [Intro to Bash (The Programming Historian)](https://programminghistorian.org/en/lessons/intro-to-bash)

Obrim un terminal d'ordres i fem proves plegats

---

## Python

<img src="https://www.fullstackpython.com/img/logos/py.png" style="width: 80%;">

Un llenguatge de programació, definit (com tots) per
- la seva sintaxi
- la seva semàntica

<span style="font-size: 0.3em;">Recurs: [Python for Everybody](https://www.py4e.com/)</span>

----

### Un exemple

```pthon
"""
Rock - Paper - Scissors
"""

import random

ROCK = "r"
PAPER = "p"
SCISSORS = "s"

TIE = "tie"
WIN = "you win!"
LOSE = "you lose!"

def compare_moves(you, computer):
  if you == computer:
    return TIE
  elif you == SCISSORS and computer == PAPER:
    return WIN
  elif you == ROCK and computer == SCISSORS:
    return WIN
  elif you == PAPER and computer == ROCK:
    return WIN
  else:
    return LOSE

you = ""

while you not in [ROCK, PAPER, SCISSORS]:
  you = input("(r)ock, (p)aper or (s)cissors? > ")

computer = random.choice([ROCK, PAPER, SCISSORS])
result = compare_moves(you, computer)

print(f"You: {you}, computer {computer}. {result}")
```

----

### Python: un llenguatge interpretat

Python és molt *human-readable*

Per tant, els ordinadors necessiten un *intèrpret*
- avalua el codi i el tradueix a codi màquina
- si quelcom no respecta la gramàtica o el vocabulari Python → error

----

### Python i les llibreries

Llibreries: col·leccions de funcions que Python no té per defecte

<img src="https://ubidots.com/blog/content/images/2022/05/what-if-i-told-you-theres-a-python-library-for-that-1.jpg" style="width: 45%;">

<span style="font-size: 0.3em;">Font: [Ubidots](https://es.ubidots.com/blog/from-device-to-dashboard-with-aws-iot-and-ubidots/)</span>

---

### Entorns de desenvolupament integrats (IDE)

<img src="/media/HumDig07/pycharm.png" style="width: 70%;">

----

#### Hello, Jupyter!

<img src="https://raw.githubusercontent.com/jupyter/jupyter.github.io/refs/heads/main/assets/share.png" style="width: 70%;">

----

#### Jupyter Lab / Jupyter notebook

<img src="/media/HumDig07/jupyterLab.png" style="width: 100%;">

----

#### Set up (1)

Ràpid, fàcil, poc generalitzable:
- visiteu https://github.com/esthersole/HumDig-binders i cliqueu `launch binder`

Més lent; útil a llarg termini si teniu espai al disc:
- visiteu https://www.anaconda.com/download/success?reg=skipped&path=distribution
  - instal·leu `Anaconda Distribution` ([vídeo](https://www.anaconda.com/docs/getting-started/anaconda/install/windows-gui-install) i instruccions)
    - indiqueu "Just me" i seguiu les instruccions d'instal·lació
  - arrenqueu un programa anomenat `Anaconda Navigator` i seleccioneu `JupyterLab`

----

#### Set up (2)

(En cas d'haver instal·lat Anaconda):
- visiteu https://github.com/esthersole/HumDig-binders
- descarregueu els fitxers amb extensió `.ipynb`
- carregueu-los al vostre JupyterLab
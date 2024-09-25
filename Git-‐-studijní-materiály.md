## Základní git příkazy
- `git clone`
- `git fetch`
- `git branch`
- `git pull`
- `git push`

## Identifikace pro Git

### Ověření, jak je to nastaveno aktuálně
- `git config user.name`
- `git config user.email`

### Nastavení vaší identifikace pro commity na školních počítačích
- `git config user.name "Anežka Husáková"`
- `git config user.email "anezka.husakova@tul.cz"`

### Nastavení vaší identifikace pro commity na domácích počítačích
- `git config --global user.name "Anežka Husáková"`
- `git config --global user.email "anezka.husakova@tul.cz"`

### Zrušení identifikace (pro všechny projekty repa v počítači)
- `git config --global --unset user.name`
- `git config --global --unset user.email`

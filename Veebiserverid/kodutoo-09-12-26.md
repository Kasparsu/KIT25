# 📝 Kodutöö: Giti harjutus, käsurea kohandamine ja Docker Desktop

**Antud:** 09.12.2026  
**Tähtaeg:** 12.01.2027 (järgmise sessiooni algus)  
**Esitamine:** Teamsi ülesande juures link oma GitHubi repole  
**Hindamine:** arvestatud / mittearvestatud. Hiljem valmis? Anna Teamsis teada, hinne parandatakse.

Kodutöö koosneb neljast osast. Osad 1 ja 4 on kohustuslik praktiline töö. Osad 2 ja 3 on
iseseisev uurimine: proovi, mis sulle sobib, ja kirjuta lühidalt üles, mida tegid ja mida arvad.
Kõik käib ühte GitHubi repositooriumisse, mille README.md on ühtlasi sinu aruanne.

Tunni kokkuvõtted: [08.12 Giti alused](08-12-26.md), [09.12 harud, merge, rebase](09-12-26.md).

---

## 1. 🌿 Giti harjutus (kohustuslik)

Loo GitHubis **avalik** repositoorium nimega `kit25-git` ja tee käsureal (Git Bash või muu
terminal) läbi järgmised sammud. Sisu võib olla ükskõik mis: nimekiri lemmikfilmidest, retsept,
väike HTML leht. Oluline on ajalugu.

1. `git init`, `README.md`, esimene commit, `remote add`, `push -u origin main`.
2. Tee haru (näiteks `lisa-filmid`), sinna vähemalt 2 commitit ja merge `main` harusse
   (fast forward).
3. **Merge konflikt:** tee uus haru, muuda seal sama faili sama rida, mida muudad ka `main`
   harus. Merge haru `main` harusse, lahenda konflikt ja tee merge commit.
4. **Rebase:** tekita uuesti sama olukord teise haruga, aga seekord lahenda konflikt haru peal
   käsuga `git rebase main` (`git add`, `git rebase --continue`) ja tee siis `main` harus merge,
   mis läheb läbi ilma merge commitita.
5. **Interaktiivne rebase:** tee harus vähemalt 3 commitit, millest ühes on kirjaviga sõnumis.
   Kasuta `git rebase -i`, et parandada sõnum (`reword`) ja panna kaks commitit kokku
   (`squash` või `fixup`).
6. Lükka vähemalt üks haru peale `main` haru GitHubi (`git push -u origin <haru>`).
7. Lisa tag `v1.0.0` ja lükka see üles (`git push --tags`).
8. Kopeeri README.md faili jaotisesse **Ajalugu** käsu `git log --oneline --all --graph`
   väljund (koodiplokina) ja kirjuta 2 kuni 3 lauset: mis vahe on merge ja rebase lahendusel
   graafis? Mida näitab `git reflog`?

Lisaharjutus soovijatele: [Learn Git Branching](https://learngitbranching.js.org/) (Main ja Remote
osad), interaktiivne ja visuaalne harude õpetus.

---

## 2. 🎨 Käsurea kohandamine (iseseisev õpe)

Tunnis nägite, et Git Bashi prompt näitab haru nime. Seda saab teha palju informatiivsemaks ja
ilusamaks. Proovi vähemalt **prompti, fonti ja kahte tööriista** allolevast nimekirjast.

### Starship prompt

[Starship](https://starship.rs/) on kiire prompt, mis töötab igas shellis (Bash, PowerShell, Zsh,
Fish) ja näitab vajadusel haru, muudatusi, programmeerimiskeele versiooni, käsu kestust jne.

- Windows: `winget install Starship.Starship`, macOS: `brew install starship`
- Git Bashis lisa faili `~/.bashrc` lõppu rida `eval "$(starship init bash)"` ja ava terminal uuesti.
- Seadistus käib failis `~/.config/starship.toml`, valmis teemad:
  [starship.rs/presets](https://starship.rs/presets/).

### Nerd Fonts ja FiraCode, mis on ligatuurid?

Starship ja mitmed tööriistad kasutavad ikoone (Giti haru, kaust, keele logo). Need on fondis
olemas ainult siis, kui see on **Nerd Font**: tavaline programmeerimisfont, millele on lisatud
tuhandeid ikoone. Lae alla [nerdfonts.com](https://www.nerdfonts.com/font-downloads) lehelt
**FiraCode Nerd Font**, paigalda see ja vali see terminali (Windows Terminal: Settings, Profile,
Appearance, Font face) ja VS Code fondiks (`"editor.fontFamily": "FiraCode Nerd Font"`).

[Fira Code](https://github.com/tonsky/FiraCode) on tuntud **ligatuuride** poolest. Ligatuur on
mitme märgi kokkusulatamine üheks kujutiseks: `=>` näeb välja nagu nool, `!=` nagu `≠`, `>=`
nagu `≥`, `===` ja `->` muutuvad üheks sümboliks. Failis on endiselt samad märgid, muutub ainult
see, kuidas font neid näitab. VS Codes lülitab need sisse `"editor.fontLigatures": true`.

### Moodsad käsurea tööriistad

Paljudele vanadele käskudele on tehtud mugavamad asendused. Windowsis saab enamiku paigaldada
käsuga `winget install <nimi>` (macOS: `brew install`, Linux: paketihaldur), Git Bashis töötavad
need pärast terminali taaskäivitamist.

| Tööriist | Asendab | Mida teeb |
|---|---|---|
| [eza](https://github.com/eza-community/eza) | `ls` | värvid, ikoonid (`--icons`), Giti olek, puuvaade (`eza --tree`) |
| [zoxide](https://github.com/ajeetdsouza/zoxide) | `cd` | jätab kaustad meelde: `z proj` hüppab sinna, kus käisid |
| [bat](https://github.com/sharkdp/bat) | `cat` | süntaksi esiletõst, reanumbrid, Giti muudatused |
| [fzf](https://github.com/junegunn/fzf) | | hägune otsing: failid, käsuajalugu (Ctrl+R), harud |
| [ripgrep](https://github.com/BurntSushi/ripgrep) (`rg`) | `grep -r` | väga kiire otsing koodist |
| [fd](https://github.com/sharkdp/fd) | `find` | lihtsam ja kiirem failide otsing |
| [lazygit](https://github.com/jesseduffield/lazygit) | | Giti kasutajaliides otse terminalis |
| [tldr](https://tldr.sh/) | `man` | lühikesed näited, kuidas käsku kasutada |

Mõned vajavad rida `~/.bashrc` faili (näiteks zoxide: `eval "$(zoxide init bash)"`), täpsem info
on iga tööriista lehel. Mugavaks kasutamiseks saab teha aliaseid, näiteks
`alias ls='eza --icons'`.

**README.md jaotisesse Terminal:** kuvatõmmis oma terminalist (uus prompt ja font), mis
tööriistad proovisid ja milline neist oli kõige kasulikum, oma `.bashrc` lisatud read
koodiplokina, ning oma sõnadega: mis on Nerd Font ja mis on ligatuur?

---

## 3. 🔭 Giti ökosüsteem (uurimine)

### GitHub CLI

[GitHub CLI](https://cli.github.com/) (`gh`) toob GitHubi käsureale: `winget install GitHub.cli`,
siis `gh auth login`. Proovi oma `kit25-git` repoga:

- `gh repo view --web` avab repo brauseris
- `gh issue create` loob issue, `gh issue list` näitab neid
- tee haru, commit ja push, siis `gh pr create` (pull request) ja `gh pr merge`

### GitHub pole ainuke

Uuri, mis on [GitLab](https://about.gitlab.com/), [Gitea](https://about.gitea.com/),
[Codeberg](https://codeberg.org/) ja [Bitbucket](https://bitbucket.org/), ülevaade:
[git-scm.com/tools/hosting](https://git-scm.com/tools/hosting). Millised neist saab ise oma
serverisse paigaldada (self-hosted) ja miks ettevõte võiks seda tahta? Soovi korral tee GitLabi
või Codebergi konto ja lükka sama repo teise remote'i (`git remote add gitlab <url>`,
`git push gitlab main`): üks repo võib olla mitmes kohas korraga.

### Graafilised kliendid

Proovi vähemalt ühte: [Sourcetree](https://www.sourcetreeapp.com/),
[GitKraken](https://www.gitkraken.com/) (Pro tasuta
[GitHub Student Developer Packiga](https://education.github.com/pack), kooli e-mailiga),
[GitHub Desktop](https://desktop.github.com/) või VS Code Source Control paneel. Ava seal oma
`kit25-git` repo ja vaata harude graafi. Valikut vaata ka
[git-scm.com/tools/guis](https://git-scm.com/tools/guis).

**README.md jaotisesse Ökosüsteem:** paar lauset iga alapunkti kohta. Mida `gh` abil tegid
(link oma PR-ile), mille poolest GitLab või Gitea GitHubist erineb, millist graafilist klienti
proovisid ja kas see oli mugavam kui käsurida.

---

## 4. 🐳 Ettevalmistus järgmiseks korraks: Docker Desktop (kohustuslik)

Järgmises tunnis tuleb konteinerite seadistamine, selleks peab Docker olema paigaldatud.

1. Paigalda [Docker Desktop](https://www.docker.com/products/docker-desktop/). Windowsis
   kasutab see WSL 2 taustasüsteemi: kui paigaldus seda küsib, luba. Kui Docker kaebab, et
   virtualiseerimine on välja lülitatud, tuleb see BIOSis sisse lülitada (Intel VT-x või AMD-V
   / SVM).
2. Käivita Docker Desktop ja kontrolli terminalis:

   ```bash
   docker --version
   docker run hello-world
   ```

3. **README.md jaotisesse Docker:** mõlema käsu väljund (koodiplokina).

Kui paigaldus mingil põhjusel ei õnnestu (vana arvuti, töö arvuti ilma administraatori
õigusteta), kirjuta Teamsis enne järgmist tundi, siis leiame lahenduse.

---

## ✅ Kontrollnimekiri

- [ ] avalik repo `kit25-git`, link Teamsi ülesande juures
- [ ] ajaloos on harud, merge commit konfliktiga, rebase, kokku pandud commit, tag `v1.0.0`,
      vähemalt üks haru peale `main` haru GitHubis
- [ ] README.md jaotised: **Ajalugu**, **Terminal**, **Ökosüsteem**, **Docker**
- [ ] `docker run hello-world` töötab

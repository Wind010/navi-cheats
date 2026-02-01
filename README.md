# navi-cheats
My Cheatsheets for [Navi](https://github.com/denisidoro/cheats)

See [VSCode extension for Navi cheatsheet highlighting](https://github.com/yanivmo/navi-cheatsheet-language)

Also see [cheat/cheatsheets](https://github.com/cheat/cheatsheets)


Add repo:
```
navi repo add https://github.com/wind010/navi-cheats
```

Or create a symbolic link from your git repository location to navi cheats directory:

Linux/MacOS:
```sh
ln -s "$(navi info cheats-path)" ~/git/navi-cheats
```

Windows:
```powershell
New-Item -ItemType SymbolicLink -Path $(navi info cheats-path)  -Value "C:\git\navi-cheats"
```
Using [Zola](https://github.com/getzola/zola) and lightweight CSS to make a pretty, FAST site that isn't a pain to manage or update. 🤞
Experimenting with `htmx`.

## performance
![lighthouse scores 2026-02-20.png](https://github.com/Wittionary/wittallen-net/blob/main/lighthouse%20scores%202026-02-20.png)

As of 2025-02-20

## contributing
1. install `zola`
2. get it running:
```powershell
# nav to site folder
cd wittallen-com/
zola serve
```
3. open [localhost:1111](http://127.0.0.1:1111)

## notes to self
All sub-directories and files within sub-directories of `./wittallen-com/content/blog/` are published via CI. These remain tracked in git just for local development and testing.

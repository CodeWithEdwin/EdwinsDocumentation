<< [Home](https://codewithedwin.github.io/EdwinsDocumentation/)

# Lokale branches opschonen
Een powershell script om lokale branches die remote verwijderd zijn te verwijderen.
Deze powershell kan in visual studio (view -> Terminal) uitgevoerd worden.
Voer dit eerst uit, zodat Git weet welke branches remote al weg zijn.
`git fetch --prune`

Voer daarna dit script uit om alle lokale branches te verwijderen die remote ook weg zijn:
(eerst SHIFT+ENTER, dan dit plakken) 

```
git for-each-ref --format='%(refname:short) %(upstream:track)' refs/heads |
    Where-Object { $_ -match ' \[gone\]$' } |
    ForEach-Object {
        $branch = ($_ -split ' \[gone\]$')[0]
        git branch -D -- $branch
    }
 ```
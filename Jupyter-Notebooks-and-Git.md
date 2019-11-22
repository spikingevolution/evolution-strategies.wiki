Wir haben vorgestern darüber unterhalten, dass jupyter notebooks nicht so gut mit git zusammenspielen, insb. weil der output der cellen das diff "kaputt" macht.

Es gibt eine einfache Lösung (Quelle: http://timstaley.co.uk/posts/making-git-and-jupyter-notebooks-play-nice/):

* `sudo apt install jq`
*  folgendes zu "~/.gitconfig" hinzufügen:

`[core]`
`attributesfile = ~/.gitattributes_global`
`[filter "nbstrip_full"]`
`clean = "jq --indent 1 \`
        '(.cells[] | select(has(\"outputs\")) | .outputs) = []  \
        | (.cells[] | select(has(\"execution_count\")) | .execution_count) = null  \
        | .metadata = {\"language_info\": {\"name\": \"python\", \"pygments_lexer\": \"ipython3\"}} \
        | .cells[].metadata = {} \
        '"
`smudge = cat`
`required = true`

dann "~/.gitattributes_global" anlegen mit folgendem Inhalt:

`*.ipynb filter=nbstrip_full`

Und dann werden alle notebooks nur noch "sauber" angecheckt. Warnung: Metadaten werden auch gelöscht. Per Default sind die irrelevant, aber wenn ihr die doch brauchen solltet, dann muss die Zeile mit `.cells[].metadata = {}` entfernt werden. Und wenn das script nicht global gelten soll, dann kann man die `gitattributes_global` einfach weglassen und für jedes projekt ein eigene `.gitattributes`  anlegen
# first steps
## generate a simple list

* Visit the window 
* __ opens a menu (if not repead)
* press 1 

now list is will be created in:
Wordlists\ActiveClass\ActiveClassTitle.txt 

## Include 
per default something like ths is in every list addet:
Example:

`
#Include ..\_globalWordLists\_global.txt

#Include ..\ChromeWidgetWin1\_global.txt

___your library open|rr||ahk|run,..\Wordlists\ChromeWidgetWin1\Gmail_Google_Chrome.txt

`
if you delete this lines (not recomandet) it doesent matter.
the #Include includes other lists to your list (must be in the first lines).

the ___your library open|rr||ahk|run,..\Wordlists\ChromeWidgetWin1\Gmail_Google_Chrome.txt
is the first real list entry in this line with vissible effect.
if you choose it it opens the file Gmail_Google_Chrome.txt in your defoult editor (for e.g. notepad++)
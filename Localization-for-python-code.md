To localize a text in a python file : 

* verify that the file include a line `from .meyectl import lingvo`
* pass your text as an argument to _() function, actually your text must be in esperanto. Use [google translate](https://translate.google.fr/?tab=rT&sl=en&tl=eo&op=translate) to translate from english to esperanto if you don't know esperanto.
  * example : logging.fatal(_('servilo haltis'))
* run `make` in motioneye directory
* edit the po files for languages you are able to translate, they are named locale/xx/LC_MESSAGES/motioneye.po . You can edit them with a text editor, or better with dedicated software like poedit or virtaal.
* rerun `make` to take your translation changes into account
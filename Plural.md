### Did you know most languages have very different rules for making words plural than English? 
Some languages don't indicate plurals (such as Japanese), while for others the word will change depending on the quantity (such as Polish). Take a look at the official [Unicode list of plural rules here](http://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html).

### To make things a bit easier, somebody has categorised the different plural types as follows:
* **zero** - used to indicate a 0 quantity.
* **one** - used to indicate a quantity of exactly 1.
* **two** - used to indicate a quantity of exactly 2.
* **few** - used to indicate a small quantity greater than 2, but this depends on the language.
* **many** - used to indicate a large number, but this also depends on the language.
* **other** - used to indicate every number that isn't covered by the above categories.
* **floating** - used to indicate a floating-point number (New). 

### How to define a key for a plural.
A native apple solution requires the plural to be defined in the file `* .stringsdict` with strange` NSStringFormatSpecTypeKey` keys. However, in L10n-swift plurals can be defined in every supported format in the simplest form.

#### *.plist
[[/Images/Plural.plist.png|Plural in *.plist format]]

#### *.stringsdict
[[/Images/Plural.stringsdict.png|Plural in *.stringsdict format]]

#### *.json
[[/Images/Plural.json.png|Plural in *.json format]]

#### *.strings
[[/Images/Plural.strings.png|Plural in *.strings format]]
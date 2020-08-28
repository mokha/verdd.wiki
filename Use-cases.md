# Use-Cases
In this page, we describe two use-cases of Veʹrdd in preserving and managing low-resourced languages. The first focuses on producing an online and printable Finnish (fin) to Skolt Sámi (sms) dictionary. The second case addresses importing, from different sources (e.g. Giella/Apertium), translations to and from Erzya (myv) and Moksha (mdf), which are then automatically combined and merged. To ensure a high-quality of information and translations, manual bulk corrections and validations are applied.

## Finnish (fin) to Skolt Sámi (sms)
Skolt Sámi is a low-resourced language with around 300 native speakers in Finland. Mosnikoff & Sammallahti 1991 dictionary<sup>1</sup> is a Finnish-Skolt Sámi hard-bound dictionary. While the dictionary is a great starting point to protect and document the language, more is needed. And this is where Veʹrdd comes in.

Veʹrdd was initially populated with a hand-written CSV file based on the Mosnikoff & Sammallahti 1991 dictionary and materials subsequentually updated by the Moshnikoffs. The CSV contained only lemma translations without any parts-of-speech, paradigms or inflections. The CSV didn't have the correct encoding and some automatic fixes were implemented to uniform the characters. In terms of the missing information, [Giella's sms2X XMLs and transducers](https://github.com/giellalt/lang-sms) built mostly by Jack Rueter with technical support from the Giella team and collaborating projects and the mediawiki hosted in Akusanat.com were to rescue the situation. With the information in them, we were capable of filling in the missing pieces where possible and to merge any duplicate instances.

As Veʹrdd offers an easy way to edit dictionary entries with a web-interface, it was possible for the language community to collaborate with the research community to achieve great outcomes. The main ones are:

- Upgrade the content of the Finnish-Skolt Sámi dictionary by adding and modifying lexemes and translations directly in Veʹrdd using the web-interface.
- Practiced and tested manually and automatically updating and approving of information, thus cleaning the database for higher-grade data.
- Build a simple pipeline to generating a printable LaTex dictionary (using cmd: `export_latex` and the [Veʹrdd's LaTeX template](https://github.com/mokha/verdd-tex)). In addition to having extra crucial information of translations in the dictionary (e.g. parts-of-speech and paradigms), the dictionary is digitalised and fully-searchable, i.e. all Skolt Sámi and Finnish characters can be found.
- Build a pipeline to XML dictionary download for online NDS dictionary [Net digital dictionary] at Giella. The online dictionary can be explored at [https://saan.oahpa.no/](https://saan.oahpa.no/) and specifically the Finnish-Skolt Sámi update at [https://saan.oahpa.no/fin/sms/](https://saan.oahpa.no/fin/sms/).
- Practiced and tested filter construction for different downloads and merges.

#### References
1. Sammallahti, Pekka & Mosnikoff, Jouni. 1991: Suomi-Koltansaame sanakirja. Lääʹdd-sääʹm sääʹnneǩeʹrjj [Finnish-Skolt Sámi Dictionary]. Ohcejohka: Girjegiisá Oy.

## Erzya (myv), Moksha (mdf) and more
The goal of this use-case is to extend Veʹrdd to allow using Apertium's monolingual and bi-directional dictionaries. Doing so not only permits Apertium users to utilize Veʹrdd for their dictionary editing purposes but also makes combining and unifying contributions in Giella and Apertium possible.

Sample scripts for [setting up Veʹrdd](https://github.com/mokha/verdd/blob/master/scripts/setup.sh) and [importing dictionaries from various sources](https://github.com/mokha/verdd/blob/master/scripts/import_languages.sh) can be found in the repository. As duplicates will exist, the command `auto_merge` is executed to automatically merge obvious duplicate cases. This process results in approximately two million words in the database!

Given the overnumerousness of the database, we decided to focus on Erzya (myv) and Moksha (mdf). In practice, this meant going through duplicate cases that the system could not merge automatically, manually indicating how these cases should be merged by editing the output of the `auto_merge` command and feeding it back to the system using `merge_lexemes` and `merge_stems`. To ensure a high-quality of information and translations, manual bulk corrections and validations are applied. Once the quality of the data reaches a satisfactory level, it can be exported back into Apertium and Giella, making both benefit from each other.

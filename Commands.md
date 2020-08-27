# Commands
Veʹrdd offers multiple commands to import, export and manage the data stored in the system. All the commands below can be execute through Django's manager as such: `python manage.py COMMAND ARGS`.

- [export_dix](#export-dix)
- [import_dix](#import-dix)
- [import_mono_dix](#import-mono-dix)
- [approve_relations](#approve-relations)
- [auto_merge](#auto-merge)
- [database_backup](#database-backup)
- [export_xml_dict](#export-xml-dict)
- [find_duplicates](#find-duplicates)
- [fix_spellings](#fix-spellings)
- [import_csv](#import-csv)
- [import_fixes_csv](#import-fixes-csv)
- [import_giella_xml](#import-giella-xml)
- [import_lexc](#import-lexc)
- [merge_lexemes](#merge-lexemes)
- [merge_stems](#merge-stems)
- [save_all_lexemes](#save-all-lexemes)

## Export Dix
To export translations in Veʹrdd into Apertium's bidirectional dictionary format (bidix), the following command can be used. As arguments, the command takes in a directory to export the dictionary to (`-d`), and the ISO code of source (`-s`) and target (`-t`) languages. Here is a usage example for exporting translations from Erzya to Moksha.
```sh
python manage.py export_dix -d ./local/xmls/ -s myv -t mdf
```

## Import Dix
This command imports the content of a all translation relations in an Apertium's bidirectional DIX file. The file to import is indicated using (`-f`), and the source and target languages are specified using (`-s` and `-t` respectively). Optionally, a boolean flag can be passed to skip querying the mediawiki side on Akusanat.com (`--ignore-affiliations`). An example for importing myv-mdf translations while ignoring the retrial of Akusanat affiliations:

```sh
python manage.py import_dix -f ./local/xmls/apertium-myv-mdf/apertium-myv-mdf.myv-mdf.dix -s myv -t mdf --ignore-affiliations
```

## Import Mono Dix
This commands import a monolingual dictionary in Apertium's format. The file is specified using (`-f`) and the language is specified using `-l`. `--ignore-affiliations` flag can be passed to the command to ignore retrieving affiliations from Akusanat.com MediaWiki. An example usage is:

```sh
python manage.py import_mono_dix -f ./local/xmls/apertium-rus/apertium-rus.rus.dix -l rus --ignore-affiliations
```

## Approve Relations
This command approves all relations in a passed CSV file (via `-f`) separated with the delimiter `-d`. The relation ID should match the one in the system and must be in the first column. Example usage:
```sh
python manage.py approve_relations -f ./local/data/approved_relations.csv -d ","
```

## Auto Merge
When performing multiple imports from various sources, some duplicate instances might appear in the system. To solve this, an automatic merging command can be used. The command finds all duplicate stems and lexemes and merges them whenever possible. The standard output of the command is instances that were successfully merged and failed cases are reported via the standard error. The command is used as:

```sh
python manage.py auto_merge > ./logs/auto_merged_success.csv 2> ./logs/auto_merged_error.csv
```

## Database Backup
It is important to perform backups on periodical basis and before performing any critical bulk changes (e.g. using `auto_merge`). The command supports backing up two types of databases (`SQLite` and `MySQL`), the type is automatically obtained from the database settings. The name of the database (`-d`) and the path to store the backup in (`-p`) are required parameters for the command. Example usage:
```sh
python manage.py database_backup -d default -p /var/www/verdd_backups/
```

The command can also used in cronjobs to perform routine backups. Run `crontab -e` and add the following command at the end of the configuration to run the backup everyday at 2:00 am.
```sh
# Run verdd backup every day at 2:00 am
0 2 * * * /var/www/verdd/venv/bin/python3.5 /var/www/verdd/manage.py database_backup -d default -p /var/www/verdd_backups/
```

## Export XML Dict
This command generates the XML following the format in https://victorio.uit.no/langtech/trunk/words/dicts/finsms/. The output is expected to be used in an online dictionary. The directory to store the generate XML in (`-d`) and the source language (`-s`) need to be passed as arguments to the command. Example:
```sh
python manage.py export_xml_dict -d ./local/xml_src/ -s fin
```

## Find Duplicates
This command finds all duplicate items and prints them. The arguments
```
-m: The database model to find duplicates in.
--filter: A filter to apply when retrieving instances from the database.
-d: The delimiter to use when producing the CSV file for duplicate instances.
--fields: The fields to display in the CSV file.
--sort: How to sort duplicate instances in each CSV row.
```

Each row in the produced CSV file consists of *n* duplicate instances each with *len(fields)* columns. Below are examples for finding duplicate lexemes and stems:

### Finding Duplicate Lexemes
```sh
# Find duplicate Erzya (myv) lexemes
python manage.py find_duplicates -m manageXML.Lexeme -d ';' --unique lexeme language --fields id lexeme language pos --filter "language='myv'" --sort=-pos > /tmp/myv-dup.csv
```

### Finding Duplicate Stems
```sh
# Find duplicate Moksha stems
python manage.py find_duplicates -m manageXML.Stem -d ';' --unique lexeme text --fields id lexeme__id lexeme__language lexeme__pos text contlex --filter "lexeme__language='mdf'" --sort=-contlex > /tmp/mdf-stem-dup.csv
```

## Fix Spellings
This command imports fixed spellings for lexemes in the database. The format that is expected `lang;correct_spelling;POS;ID;misspelled_word;POS`. Usage example:
```sh
python manage.py fix_spellings -f ./local/data/Adj-workspace_2020-05-19b.csv -d ";"
```

## Import CSV
Import translation pairs from a simple CSV file (e.g. `lexeme_1;lexeme_2`).
```sh
python manage.py import_csv -f ./local/data/Suomi-koltansaame_sanakirja_v1991_30052013.csv -s fin -t sms -n smsfin2004 -d ';'
```

## Import Fixes CSV
This command imports a CSV file into the database by updating existing lexemes and adding new ones.

```sh
python manage.py import_fixes_csv -f ./local/data/lexemes-not-lexemes_2019-09-25_reduced_02.tsv -d '\t'
```

## Import Giella XML
This command imports the content of a all Giella XML documents in a directory specified by (`-d`). Add `--ignore-affiliations` to ignore querying Akusanat.com and to speed up imports.

```sh
python manage.py import_giella_xml -d ./local/XML/lang-myv/src/fst/stems/ --ignore-affiliations
```

## Import LEXC
This command imports the content of a all Giella LEXC files in a directory specified by (`-d`). The language (`-l`) of stems in the lexc file is required. Passing `--ignore-affiliations` ignores querying Akusanat.com and speeds up importing stems.

```sh
python manage.py import_lexc -d ./local/XML/lang-myv/src/fst/stems/ -l myv --ignore-affiliations
```

## Merge Lexemes
To merge duplicate lexemes, this command can be used. The input file (`-f`) is a CSV file where the first lexeme in each row is considered as the main lexeme. The first field of each lexeme must be the lexeme's ID in the database. `-l` indicates the length of each lexeme instance, for instance if for each lexeme the ID, language, POS and lexeme text are given, `-l` should be 4.

```sh
python manage.py merge_lexemes -f ./local/data/Adj-workspace_2020-05-17a.tsv -l 4 -d '\t'
```

## Merge Stems
This command merges duplicate stems in a CSV file (`-f`) separated by `-d` delimiter. The first stem in each row is considered the main stem and the stem's ID must be the first value. `-l` is the number of values each stem instance has in the CSV file.

```sh
python manage.py merge_stems -f ./local/data/mdf-stem-dup_with-pos.csv -d ';' -l 6
```

## Save All Lexemes
In some cases, a new database field for lexemes, which is automatically generated, is introduced (e.g. consonance and alliteration). When such a field is created, existing lexemes will not be automatically updated to reflect the new field. To address this, a script that saves all lexemes is needed to apply the change. This command achieves this:
```sh
python manage.py save_all_lexemes
```

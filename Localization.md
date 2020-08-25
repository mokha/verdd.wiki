# Localization

Veʹrdd is currently localized into English, Finnish, Spanish, Portuguese, Russian and Erzya. To add translate the system into a new language, generate the .po files by running the following command with the desired language code (`ar` in this example).

```sh
python manage.py makemessages -l 'ar' # ar=Arabic
```

Once execute, a new folder with the language code will be created inside the `locale` folder. Translate the strings in the `django.po` file for the language using tools such as [poedit](https://poedit.net/).

When you are happy with the translations, add the language to `LANGUAGES` in `verdd/settings/base.py`:
```python
LANGUAGES = (
    ...
    ('ar', _('Arabic')),
)
```

Lastly, compile the translations with `python manage.py compilemessages` and restart Veʹrdd to activate the new settings.

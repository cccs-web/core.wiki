We are using django-modeltranslation to maintain the translation fields on the models and present them effectively both on the front end and in administration.

The range of languages is specified in settings.LANGUAGES.

If you change the languages setting you need to use one or more of these commands:

1. `(staging)webcore:~/staging $ django sync_translation_fields`

    This will add all new translation fields for the models and fields specified in the module translation.py files.

1. `(staging)webcore:~/staging $ django update_translation_fields`

    This will migrate any existing default into the default language field. This has been done once, so unless you are planning on changing the default language and removing English, you probably will not need to worry about this one.

1. `(staging)webcore:~/staging $ django remove_unused_translation_fields`

    This will remove fields that are no longer specified in settings.LANGUAGES.
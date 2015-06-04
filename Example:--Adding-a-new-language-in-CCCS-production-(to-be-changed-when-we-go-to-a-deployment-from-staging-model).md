# Procedure involves adding to common.py and adding to base.html.

## Adding to common.py

Coding section of interest in /core/settings/includes/common.py:

# Language code for this installation. All choices can be found here:
# http://www.i18nguy.com/unicode/language-identifiers.html
LANGUAGE_CODE = "en"

USE_MODELTRANSLATION = True

USE_I18N = True

from django.utils.translation import ugettext_lazy as _

LANGUAGES = (
    ('en', _('English')),
    ('fr', _('French')),
    ('id', _('Indonesian')),
    ('ru', _('Russian')))

# Keep slugs etc. in English when generated automatically
MODELTRANSLATION_PREPOPULATE_LANGUAGE = 'en'
MODELTRANSLATION_DEFAULT_LANGUAGE = 'en'

---snip---
In my learning case, I added the line above "    ('id', _('Indonesian')),".  So to add a new language, you find out the correct code, say it is nl, and
then add:

    ('nl', _('New Language')),

Don't do the above literally as it is of course wrong, and just an example.  An real example for Spanish would be:

    ('es', _('español')),
---snip---
Then you need to update the base.html file, which has an if statement assigning flags to each of the languages.  This
assignment of flags is CCCS policy.  Any time you spend finding out which flag is to be used is added administrative
time to this task, and expands estimates.  In the case of Spanish, even though the Mexico has the most Spanish speakers
of any country in the world, probably you would equate Spanish with the Spanish flag.  Thus you'd make sure the following
is in place:

                        {% elif "es" == language.code %}
                            <img src="/media/uploads/images/flags/Spain.png" alt="{{ language.code }}" />

All the actual images are already in place, so you just need to add the line above to get it to work.  Then, the hardest part, in several steps,
is to re-initialize template and data use with the following commands:

Presume you are starting from the ubuntu account, already accessing the shell. Then:

$ sudo su - cccs
workon production
django sync_translation_fields
# You will be prompted for a bunch of changes.  Answer affirmatively to each until you do them all (some 20 or more prompts, so have patience).
Then back out again to the ubuntu account and go to your maintenance account, which for me is "xeno":
sudo su - xeno
# and do the following command:
sudo service cccs_production restart
---snip---
That should be it.  Check the site, and make sure your changes went through properly, and you should be good to go.

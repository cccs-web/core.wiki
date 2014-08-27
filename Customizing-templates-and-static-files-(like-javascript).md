Any Django application has the option to override templates and static files that occur in apps that follow it in the settings.INSTALLED_APPS.

This can become confusing and it may be necessary to use the shell to determine exactly what file corresponds static file name:

```
In [1]: from django.contrib.staticfiles import finders

In [2]: finders.find('css/custom.css')
Out[2]: u'/home/paul/wk/cccs/core/theme/static/css/custom.css'
```

Finding the source template file is a little trickier because there may be more than one: It is best to use the django_debug_toolbar to see what templates have contributed to any given page.

To keep things reasonably simple, we have a 'special' app in cccs called (theme)[https://github.com/cccs-web/core/tree/master/theme]. This app is used to override the presentation templates and static files supplied by other apps (such as mezzanine) in order to change them as needed to match our theme (hence the name).

To override any static file or template, a static or template file with exactly the same relative path and name must be added to the theme app (there are plenty of examples there already if this is unclear).

The theme app is really all about front end presentation.
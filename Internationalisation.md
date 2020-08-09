# Internationalisation Support

## Prerequisites

These make commands are only available for the Linux development environment. So, if you want to do ```make compile-translation-strings``` or ```make update-translation-strings```, make sure you follow [Development on Linux](https://github.com/AIFDR/inasafe/wiki/Development-on-Linux). In addition, you should also have qt4-linguist-tool installed. Execute:

```
sudo apt-get install qt4-linguist-tools
```

You can also use this docker image: [Docker Translation](https://hub.docker.com/r/kartoza/docker-translation/) that contains all the dependencies. There are some Make commands using this image.

## Mark String for Translation

* Classes that inherit from QObject should use the form `self.tr('foo')`
* String replacement arguments should be provided using the `format` method. Example:
   ```
   self.tr("layer {layername} already exists and overwrite is {overwrite}").format(
       layername=layername, overwrite=overwrite)
   ```
   Make sure that the `format` is outside `self.tr` function.
* String that comes from `.ui` file from Qt Designer should be marked as translatable.
* Avoid putting the long string in the .ui file since it will put HTML tag around it, and more difficult to translate.


### Translation Workflow

When new strings have been added as described above the procedure to
translate them is (an example is given for LANG=de):

* run `make update-translation-strings` (or `make docker-update-translation-strings` ) to collect all strings marked for translation
* Using either an editor or the tool Qt Linguist or Transifex provide translations in the
  file: kadasrouting/i18n/kadasrouting_de.ts (This is for the German translation, you can add another one).
* run `make compile-translation-strings` or (`make docker-compile-translation-strings`) to make the translations available

## Transifex

### Initial setup

Things you need to do once per Client Computer:

* Create a Transifex account on http://www.transifex.com
* `sudo pip install transifex-client`
* go to `/tmp` and run `tx init` to create your `.transifexrc` file

Your `.transifexrc` should follow this template : 
```
[https://www.transifex.com]
hostname = https://www.transifex.com
password = XXXXXXX
token =
username = YYYYYYYY
```

Transifex calls files 'resources' and each resource you upload can be
translated into any of the locales you have set up in transifex.
Currently, Kadas Routing Plugin only has one resource under the i18n directory. It's a Qt-based .ts file.

### Transifex project

The Kadas Routing Plugin translation is available on [Kadas Routing Plugin Project](https://www.transifex.com/ismailsunni/kadas-routing-plugin/dashboard/). To add a translation, one needs to be a translator of the project and a transifex account (free). Please contact the admin to know how to do it.

### Pulling and pushing changes from transifex

A typical session to pull the update and then push strings to transifex looks like
this
::

    tx pull -a -f
    make update-translation-strings
    git add i18n
    git commit -m "Translation file updates" -a
    tx push -s


Which pushes the updated translations files to transifex at the end
ready for further input from translators.

## QtLinguist
Beside Transifex we can also translate by using QtLinguist. This free, open-source application can be downloaded and used to translate Qt translation files offline.

## Preparing for a release

As a developer, before a release you should do:

* Run `make update-translation-strings` (or `make docker-update-translation-strings`) to update the translation files.
* Upload the translation strings to transifex.
* Instruct your translators to open the .ts file for their locale with
  QtLinguist (by downloading from transifex), or to use the online tools
  transifex provides.
* Commit the returned file from the translator when all strings have been
  translated by downloading it from transifex and replacing the file in the
  source tree.
* Run `make compile-translation-strings` or (`make docker-compile-translation-strings`) to create binary loadable
  translations (.qm files).
* Ensure the .qm files are distributed with the release (the .ts files do not
  need to be released).

Note:
- `make update-translation-strings` is non-destructive. That is, you can safely run it as many times as you like, new strings will be added to it, deprecated strings will be left in place and already translated strings will remain translated.
- `make test-translations` (or `make docker-test-translations`) can be used to know how much-untranslated strings.
- These commands are tested in Ubuntu only.
- This Wiki is adapted from [InaSAFE wiki](https://github.com/inasafe/inasafe/wiki/Internationalisation)
When creating a pull request that introduces new translation keys, it is important that the new keys will eventually be added to the corresponding [LocaleApp](http://localapp.com) project of the repository.

* Provide translations of all new keys for all supported locales (at the moment `en` and `de`) by placing  files in the `config/locales/new` directory:

        # config/locales/new/my_feature.en.yml
        en:
          pageflow:
            my_new_key: "A Translation"

        # config/locales/new/my_feature.de.yml
        de:
          pageflow:
            my_new_key: "Eine Übersetzung"

* Use the decomposed gem name as a key prefix, i.e. if you are adding a translation key for the `pageflow-external-links` gem, add keys of the form `pageflow.external_links.some_key`.

After your pull request has been merged, keys from your yaml file will eventually be imported into the LocaleApp project by one of the maintainers. Once translation files have been updated, the `new` directory will be removed.
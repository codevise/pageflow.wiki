#### Do not Call your Generated Application `pageflow`

It leads to conflicting constant names and prevents the generator and the app from running.

**Solution**: `rails new pageflow_something` and NOT `rails new pageflow`

#### Devise Migration without File Extension

Some versions of Devise seem to generate a migration without a file extension. When running `migrate` the file is ignored causing the following migrations to fail.

**Solution**: Add `.rb` extension to `db/migrate/xxxx-devise_create_users` file.

#### Missing Translations in Editor

Sometimes, after updating the `pageflow` gem or installing a new page type, missing translations appear inside the editor. This is caused by the `i18n-js` gem not picking up new translations. See the discussion in issue [#100](https://github.com/codevise/pageflow/issues/100) for some background.

**Solution**: Remove the sprockets cache directory located at `tmp/cache/assets/development/sprocket` and restart your app.
#### Do not Call your Generated Application `pageflow`

It leads to conflicting constant names and prevents the generator and the app from running.

**Solution**: `rails new pageflow_something` and NOT `rails new pageflow`

#### Devise Migration without File Extension

Some versions of Devise seem to generate a migration without a file extension. When running `migrate` the file is ignored causing the following migrations to fail.

**Solution**: Add `.rb` extension to `db/migrate/xxxx-devise_create_users` file.
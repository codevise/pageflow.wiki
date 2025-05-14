> [!WARNING]
> This page is still work in progress.

Pageflow 16.2 switches from the unmaintained [Webpacker](https://github.com/rails/webpacker) gem to [Shakapacker](https://github.com/shakacode/shakapacker).

## Shakapacker Migration

In your host application, delete all Webpacker related files:

* `bin/webpack`
* `bin/webpack-dev-server`   
* `config/webpack/development.js`
* `config/webpack/environment.js`
* `config/webpack/production.js`
* `config/webpack/test.js`
* `config/webpacker.yml`

Remove entries for `webpacker` and `uglifier`from your `Gemfile` and add `shakapacker` and `terser` instead:

```diff
# Gemfile
- gem 'uglifier', '>= 1.3.0'
+ gem 'terser', '~> 1.1'

- gem 'webpacker', '~> 4.2'
+ gem 'shakapacker', '~> 7.1'
```

Then run 

```
$ bundle install
```

and change your production environment to use `terser`:

```diff
# config/environments/production.rb
-  config.assets.js_compressor = :uglifier
+  config.assets.js_compressor = :terser
```

Install Shakapacker:

```
$ ./bin/rails shakapacker:install
```

This will ask to override your `package.json` file. If you have customized the file, review the diff. Otherwise accept the change.

Re-run the Pageflow Scrolled install generator and review changes:

```
$ ./bin/rails generate pageflow_scrolled:install
```
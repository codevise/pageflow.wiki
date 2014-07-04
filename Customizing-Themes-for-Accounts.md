**This documentation refers to features which will be part of the next gem release and are currently only available on the `master` branch.**

Themes consist of stylesheets and images which alter the look of a Pageflow installation. Pageflow comes with a default theme which is registered by the `pageflow:install` generator. To add a custom theme to your application, run the following command inside your Pageflow app directory:

    $ rails generate pageflow:theme my_custom_theme

The generator copies the default theme's assets to `app/assets/images/pageflow/themes/my_custom_theme` and `app/assets/stylesheets/pageflow/themes/my_custom_theme`. You can now replace images, add custom styles or alter SCSS variables defined in `app/assets/stylesheets/pageflow/themes/my_custom_theme.css.scss`.

Finally you have to register the theme in the Pageflow initializer:

    # config/initializers/pageflow.rb
    Pageflow.configure do
      config.themes.register(:my_custom_theme)
    end

After restarting the app server, the custom theme can be selected in the account admin form.

The theme stylesheet `pageflow/themes/my_custom_theme.css` is automatically added to the list of precompiled assets.
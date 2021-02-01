prefix with `lando ` if running locally:

```
composer outdated "drupal/*"
composer update drupal/core 'drupal/core-*' --with-all-dependencies
```
As needed:
```
drush updatedb
drush cache:rebuild
```

See: https://www.drupal.org/docs/updating-drupal/updating-drupal-core-via-composer
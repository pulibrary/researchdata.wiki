```
composer outdated "drupal/*"
composer update drupal/core-recommended --with-dependencies
```
As needed:
```
drush updatedb
drush cache:rebuild
```

See: https://www.drupal.org/docs/updating-drupal/updating-drupal-core-via-composer
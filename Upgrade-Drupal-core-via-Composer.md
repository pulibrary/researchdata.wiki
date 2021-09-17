Prefix with `lando ` if running locally:

```
composer outdated "drupal/*"
composer update drupal/core-recommended --with-all-dependencies
git check out sites/README.txt 
```
As needed:
```
drush updatedb
drush cache:rebuild
```

See: https://www.drupal.org/docs/updating-drupal/updating-drupal-core-via-composer
Prefix with `lando ` if running locally:

```
composer outdated "drupal/*"
composer update drupal/core-recommended --with-all-dependencies
git check out sites/README.txt 
```
Also check if updates to .htaccess or robots.txt conflict

As needed:
```
drush updatedb
drush cache:rebuild
```

See: https://www.drupal.org/docs/updating-drupal/updating-drupal-core-via-composer
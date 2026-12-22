# mysql-redefine

Drop-in shim that redefines PHP's removed `mysql_*` functions on top of `mysqli` so old PHP scripts can still run on PHP 7+.

Treat this as a temporary bridge while you migrate to `mysqli` or PDO with prepared statements. Running legacy `mysql_*` query patterns in production carries real security risks if the code isn't already sanitizing inputs carefully.

## Usage

Grab [mysql_redefine.php](mysql_redefine.php) and include it at the top of your entry script:

```php
<?php
include_once('mysql_redefine.php');
```

## License

See [LICENSE](LICENSE).

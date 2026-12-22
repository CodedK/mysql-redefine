# mysql-redefine

Compatibility shim that redefines removed PHP `mysql_*` functions using `mysqli` on PHP 7+.

Use this only as a temporary bridge for legacy codebases. Migrating directly to `mysqli` or PDO with prepared statements is safer and avoids legacy API quirks.

## Usage

Download [mysql_redefine.php](mysql_redefine.php) and include it at the top of your entry script:

```php
<?php
include_once('mysql_redefine.php');
```

## License

See [LICENSE](LICENSE).

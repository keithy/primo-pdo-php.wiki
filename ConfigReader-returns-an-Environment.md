An "Environment" represents all of the configuration options for an instance of a database, whatever the weather. To read a Phinx configuration file in the php format, and select an environment.
``` 
$reader = new ConfigReader( __DIR__.'db_credentials.php' );
$environment = $reader->choose('production');
```
## Enhancements to the basic phinx configuration.

### Advanced usage for per-client, per-user, or per-scope
```
$client = $reader->choose('main')->atPut( 'PER_CLIENT', $id )->migrate();
```
Selecting the "main" environment, substitute the %%PER_CLIENT%% with `$id` in all of the first level string settings. This could be used to, have a different database directory (sqlite), name, or table_prefix per client,  or even individual usernames and passwords.
```
... 'dir' => '/data/client_%%PER_CLIENT%%'
... 'name' => 'client_%%PER_CLIENT%%',
```
Finally: the migrations are applied for that environment. A 'migrate' setting can specify the target migration date/number.
```
...                 'migrate' => [
                        'target' => '0001',
                        'seeders' => false
                    ],
```
### Advanced usage for fixtures:
```
$test_fixture = $reader->choose('empty')->which('snapshots')->recreate()->copyTo( $reader->choose('empty') );
```
Selecting the "empty" environment, apply the optional configuration "snapshots", which changes the working directory to a cache of pre-prepared fixtures. In that folder, delete any existing database, and create a new one by applying migrations, and seeders as specified within the "empty" environment. Copy the result to overwrite the normal "empty" database, returning the result as the fixture... Oh and then we want to use the database!
```
$pdo = $test_fixture->pdo()->addLog( function( $sql ) {...} );
```
### Defaults File
If a defaults file is referenced, then this is loaded first:
```
return [ 'paths' => [ 'defaults' => __DIR__ . '/defaults.php' ] ];
```

### Helpers for Adapters

The additional field 'helper' refers to a PDOHelpers class, that may be used for providing customised services, such as a bespoke implementation of data import/export/backup or copying. The 'helper' defaults to the value of 'adapter'.

### Defaults per helper/adapter

The following is an extract from: https://github.com/keithy/primo-pdo-php/blob/master/okay/_fixtures/phinx.php
```
...        'sqlite' => [
                'dir' => '/tmp/primo-pdo/fixtures',
                'which' => [
                    'snapshots' => [
                        'dir' => '/tmp/primo-pdo/snapshots' ] ] ],
```
For all 'sqlite' based environments, this sets the default working directory and provides an alternative that can be selected by `->which('snapshots')`






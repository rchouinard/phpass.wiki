## Library Structure

The library is laid out according to the [PSR-0 standard](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-0.md), which makes the library structure pretty easy to follow. the use of PHP namespaces matches the directory structure as well,  so that `Phpass\Hash\Adapter\Bcrypt` can be found in _<library_path>/Phpass/Hash/Adapter/Bcrypt.php_.

## Hash Modules

The library provides a number of hashing modules, all of which implement the `Phpass\Hash\Adapter` interface. This interface exposes five public methods:

```php
<?php
namespace Phpass\Hash;

interface Adapter
{
    public function crypt($password, $salt = null);
    public function genSalt($input = null);
    public function verify($input);
    public function verifyHash($input);
    public function verifySalt($input);
}
```

### crypt($password, $salt = null)

Returns either the hashed value of the input password, or a standard crypt() error string, _*0_ or _*1_. In case of error, the returned string is guaranteed to be different than the passed in config or hash string.

<dl>
  <dt>$password</dt>
    <dd>The string to be hashed.</dd>
  <dt>$salt</dt>
    <dd>Optional config string or stored hash value. If none is provided, a new hash will be generated using the module's default settings.</dd>
</dl>

#### Example

```php
<?php

// Returns a hash value using the module defaults
$hash = $adapter->crypt($password);

// Returns a hash value using options set in the config string
$hash = $adapter->crypt($password, $config);

// Returns the error string *0
$hash = $adapter->crypt($password, $brokenConfig);

// Returns the error string *1
$hash = $adapter->crypt($password, '*0');
```

### genSalt($input = null)

Returns a valid configuration string for the module, optionally using `$input` as a source of random bytes. It's recommended to leave `$input` as `null` and let the library generate this data.

<dl>
  <dt>$input</dt>
    <dd>Optional string to use as a source of random data when generating the salt string.</dd>
</dl>

#### Example

```php
<?php

// Returns a config string for the module
// Using the bcrypt module, this might look like
// $2y$12$ttpK4D.X5Xi/RlLkJicOOe
$salt = $adapter->genSalt();

// Above value can then be used to generate a hash
// Following the example above, this will generate the
// hash $2y$12$ttpK4D.X5Xi/RlLkJicOOe1k4eL08OdHTzbbtCMBLalvTeb.VHknS
$hash = $adapter->crypt('password', $salt);
```

### verify($input)

Returns true if the input value is a valid salt/config or hash string for the module, false otherwise.

<dl>
  <dt>$input</dt>
    <dd>Hash or config string to verify.</dd>
</dl>

### verifyHash($input)

Returns true if the input value is a hash string for the module, false otherwise.

<dl>
  <dt>$input</dt>
    <dd>Hash string to verify.</dd>
</dl>

### verifySalt($input)

Returns true if the input value is a valid salt/config string for the module, false otherwise.

<dl>
  <dt>$input</dt>
    <dd>Config string to verify.</dd>
</dl>
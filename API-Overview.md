## Library Structure

The library is laid out according to the [PSR-0 standard](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-0.md), which makes the library structure pretty easy to follow. the use of PHP namespaces matches the directory structure as well,  so that `Phpass\Hash\Adapter\Bcrypt` can be found in _<library_path>/Phpass/Hash/Adapter/Bcrypt.php_.

# Password Hashing

## Hash Manager

The `Phpass\Hash` class is designed to provide a wrapper around the various hash modules in order to provide a simple API for creating and verifying password hashes.

```php
<?php

// Use the SHA-512 crypt module 
$phpass = new Phpass\Hash(new Phpass\Hash\Adapter\Sha512Crypt);

// Create a hash from a password string
$hash = $phpass->hashPassword($password);

// Check if a user's password matches
if ($phpass->checkPassword($password, $hash)) {
    // User can be authenticated
}
```

### Configuring the Hash Manager

The hash manager can be configured with any of the hashing modules simply by passing in a configured module. This can be done by passing the module into `Phpass\Hash::__construct()`, using `Phpass\Hash::setAdapter()`, or using the _adapter_ option key.

```php
<?php

// Configure SHA-512 crypt adapter to use a custom iteration count
$module = new Phpass\Hash\Adapter\Sha512Crypt(array (
    'iterationcount' => 20000,
));

// Use the configured module in the hash manager
$phpass = new Phpass\Hash($module);

// Alternatively, pass the module in along with other manager
// options. In this case, the hash manager will run password
// strings through HMAC(SHA-256, GXu[D3OZes;jr6SH, password)
// before passing them to the adapter.
$phpass = new Phpass\Hash(array (
    'adapter' => $module,
    'hmacAlgo' => 'sha256',
    'hmacKey' => 'GXu[D3OZes;jr6SH',
));
``` 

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

### string crypt(string $password, string $salt = null)

Returns either the hashed value of the input password, or a standard crypt() error string, _*0_ or _*1_. In case of error, the returned string is guaranteed to be different than the passed in config or hash string.

<dl>
  <dt>string $password</dt>
    <dd>The string to be hashed.</dd>
  <dt>string $salt</dt>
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

### string genSalt(string $input = null)

Returns a valid configuration string for the module, optionally using `$input` as a source of random bytes. It's recommended to leave `$input` as `null` and let the library generate this data.

<dl>
  <dt>string $input</dt>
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

### boolean verify(string $input)

Returns true if the input value is a valid salt/config or hash string for the module, false otherwise.

<dl>
  <dt>string $input</dt>
    <dd>Hash or config string to verify.</dd>
</dl>

### boolean verifyHash(string $input)

Returns true if the input value is a hash string for the module, false otherwise.

<dl>
  <dt>string $input</dt>
    <dd>Hash string to verify.</dd>
</dl>

### boolean verifySalt(string $input)

Returns true if the input value is a valid salt/config string for the module, false otherwise.

<dl>
  <dt>string $input</dt>
    <dd>Config string to verify.</dd>
</dl>
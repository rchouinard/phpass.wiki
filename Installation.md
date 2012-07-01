## Prerequisites

The PHP Password Library requires PHP 5.3+ in order to work. PHP 5.3.8+ is recommended due to a couple of flaws that exist in PHP versions <=5.3.7, detailed in [CVE-2011-2483](http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2011-2483) and [bug #55439](https://bugs.php.net/bug.php?id=55439). Developers are strongly advised to upgrade to PHP versions > 5.3.7 as soon as possible.

In order to generate secure salt values, either the [openssl extension](http://www.php.net/manual/en/book.openssl.php) or the [mcrypt extension](http://www.php.net/manual/en/book.mcrypt.php) should be installed and enabled. Additionally, some hash modules may require the [hash extension](http://www.php.net/manual/en/book.hash.php) to be installed and enabled.

## Installation

The PHP Password library supports installation via [PEAR](http://pear.php.net/) or [Composer](http://getcomposer.org/). Developers are also welcome to simply download the source files and place them somewhere in the include path for their projects.

### Composer

The library is available in the default [Packagist](http://packagist.org/) repository as [rych/phpass](http://packagist.org/packages/rych/phpass). Installation is as easy as adding the package name to your `composer.json` file and running the composer utility.

```json
{
  "require": {
    "rych/phpass": "2.1"
  }
}
```

```bash
php composer.phar install
```

### PEAR

Installation via PEAR is a simple matter of adding the [PEAR channel](http://rchouinard.github.com/pear/) and installing the `rych/PHPass` package.

```bash
pear channel-discover rchouinard.github.com/pear
pear install rych/PHPass
```
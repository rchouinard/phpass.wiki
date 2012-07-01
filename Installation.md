## Prerequisites

The PHP Password Library requires PHP 5.3+ in order to work. PHP 5.3.8+ is recommended due to a couple of flaws that exist in PHP versions <=5.3.7, detailed in [CVE-2011-2483](http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2011-2483) and [bug #55439](https://bugs.php.net/bug.php?id=55439). Developers are strongly advised to upgrade to PHP versions > 5.3.7 as soon as possible.

Additionally, some hash modules may require the [hash extension](http://www.php.net/manual/en/book.hash.php) to be installed and enabled.

In order to generate secure salt values, either the [openssl extension](http://www.php.net/manual/en/book.openssl.php) or the [mcrypt extension](http://www.php.net/manual/en/book.mcrypt.php) should be installed and enabled.
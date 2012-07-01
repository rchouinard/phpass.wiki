## Prerequisites

The PHP Password Library requires PHP 5.3+ in order to work. PHP 5.3.8+ is recommended due to a couple of flaws that exist in PHP versions <=5.3.7.

The first of these is actually a flaw in the BCrypt implementation bundled with PHP which affected passwords with non-ASCII characters. This flaw is detailed in [CVE-2011-2483](http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2011-2483).

The second issue was a bug introduced in PHP 5.3.7 which affects the MD5 crypt implementation. This issue is detailed in [bug #55439](https://bugs.php.net/bug.php?id=55439).

Developers are strongly advised to upgrade to PHP versions > 5.3.7 as soon as possible.
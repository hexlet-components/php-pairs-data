<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=php-pairs-data">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# php-pairs-data

[![CI](https://github.com/hexlet-components/php-pairs-data/actions/workflows/phpci.yaml/badge.svg)](https://github.com/hexlet-components/php-pairs-data/actions/workflows/phpci.yaml)
[![Check](https://github.com/hexlet-components/php-pairs-data/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/php-pairs-data/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=php-pairs-data), образовательного проекта.

Functions for working with Lists.

## Examples

```php
<?php

use function Php\Pairs\Data\Lists\l;
use function Php\Pairs\Data\Lists\length;
use function Php\Pairs\Data\Lists\filter;
use function Php\Pairs\Data\Lists\toString;

$list = l(1, 2, 3, 4, 5, 6);
$length = length($list); // $length = 6;
$filter = filter($list, fn($x) => $x % 2 == 0);
$result = toString($filter); // $result = "(2, 4, 6)";
```

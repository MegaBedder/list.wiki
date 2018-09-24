## This is the coding guide for our project

If you want to commit to our project, please read this document, it will help you to understand how we are working.

## PHP
### Functions and procedures do only have one exit

Not allowed:
```PHP
    public function example($isTrue) {
        if (!$isTrue) {
            return;
        }
        // Do something
    }
```

Allowed:
```PHP
    public function example($isTrue) {
        if (!$isTrue) {
            $result = false;
        } else {
            // Do something
            $result = true;
        }
        return $result;
    }
```

### Classes, functions and procedures should have a PHPDocumentator header
Example:
```PHP
<?php
/**
 * Description of example
 *
 * @author sjstoelting
 * @package MODX
 */
class example {
    /**
     * Example for a private variable
     * @var string
     */
    private $_something;


    /**
     * Constructor, does something
     *
     * @param string $something
     */
    public function __construct($something) {
        $this->_something = $something;
    }
}
```

### Unit tests for PHP with PHP
Unit should be done
If you are not familiar with unit tests, feel free to ask the team

### Control structures are always with brackets
It is easier to handle control structures, when they are all formatted in the same way.
Example:
```PHP
if (!$isTrue) {
    $result = false;
} else {
    $result = true;
}
```

### Concatenate string with a space on the left and the right side of the connector
Example:
```PHP
$result = $something . ' Test';
```

## SQL
* Table and column names with white spaces are not allowed.
* Table and column names, that also represent system commands or functions are not allowed
* Table and column names do not need quotes if you respect the previous rules.
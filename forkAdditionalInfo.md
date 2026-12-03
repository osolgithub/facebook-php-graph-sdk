###  Git URL

https://github.com/osolgithub/facebook-php-graph-sdk/

https://github.com/osolgithub/facebook-php-graph-sdk/settings/hooks

https://github.com/osolgithub/facebook-php-graph-sdk/releases



### Packagist URL

https://packagist.org/packages/osolsolutions/facebook-php-graph-sdk

### Composer Changes made
    "autoload": {
        "psr-4": {
            "Osolsolutions\\FacebookPhpGraphSdk\\": "src/"
        }
    },
Changed to 		

    "autoload": {
        "psr-4": {
            "Facebook\\": "src/Facebook/"
        },
        "files": ["src/Facebook/polyfills.php"]
    },
	
### Reade me Changes

```sh
composer require facebook/graph-sdk
```	

to

```sh
composer require osolsolutions/facebook-php-graph-sdk
```
### Similarly named composer packages

1. helixdigital-io/facebook-php-graph-sdk : [packagist](https://packagist.org/packages/helixdigital-io/facebook-php-graph-sdk), [git](https://github.com/helixdigital-io/facebook-php-graph-sdk)
2. magefan/facebook-php-graph-sdk
3. sigma-smartcomm/facebook-php-graph-sdk
4. triwinvendor/facebook-php-graph-sdk	
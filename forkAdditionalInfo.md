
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
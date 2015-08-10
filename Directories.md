Directories

The root directory contains the following subdirectories:

- `_common` - files common to all applications.
- `_environments` - environment configs.
- `_init` - contains initialization scripts
- `backend` - backend web application.
- `console` - console application.
- `frontend` - frontend web application.

Root directory contains a set of files.

- `.gitignore` contains a list of directories ignored by git version system. If you need something never get to your source
  code repository, add it there.
- `composer.json` - Composer config described in [Configuring Composer](wiki/Configuring-Composer).
- `LICENSE.md` - license info. Put your project license there. Especially when opensourcing.
- `README.md` - basic info about installing template. Consider replacing it with information about your project and its installation.
- `yii` - console application bootstrap.
- `yii.bat` - same for Windows.

the _init directory contains the following files.

- `init` - contains initialization script described in [Configuration and environments](wiki/Configuration-and-environments).
- `requirements.php` - Yii requirements checker.
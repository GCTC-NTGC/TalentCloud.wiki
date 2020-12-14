# Coding Style Guide

[PHP Standards](https://github.com/GCTC-NTGC/TalentCloud/wiki/Coding-Style-Guide#php-standards) **|** [TypeScript Standards](https://github.com/GCTC-NTGC/TalentCloud/wiki/Coding-Style-Guide#typescript-standards) **|** [IDE Integration](https://github.com/GCTC-NTGC/TalentCloud/wiki/Coding-Style-Guide#ide-integration)

***

This document outlines proposals for key areas of back-end development that attempt to enhance and improve efficiency on the project.

## PHP Standards

The Talent Cloud team follows established PHP coding standards to ensure the codebase is easy to read and maintainable.

Our [custom ruleset file](https://github.com/GCTC-NTGC/TalentCloud/blob/dev/ruleset.xml) uses the [PSR-2 coding standard](https://www.php-fig.org/psr/psr-2/) as a base, and adds some additional checks on top:
- [Type hints for functions](https://github.com/slevomat/coding-standard#slevomatcodingstandardtypehintstypehintdeclaration-)
- [Documentation for functions](https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/Squiz/Sniffs/Commenting/FunctionCommentSniff.php)
- [Inline comment standards](https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/Squiz/Sniffs/Commenting/InlineCommentSniff.php)
- [Variable comment standards](https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/Squiz/Sniffs/Commenting/VariableCommentSniff.php)
- [Quote style standards](https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/Squiz/Sniffs/Strings/DoubleQuoteUsageSniff.php)

The commenting standards are set to "warning" severity (green underline) as they do not affect code performance.

## TypeScript Standards

The Talent Cloud team uses ESLint for both linting and formatting our TypeScript files.

Our [ESLint config](https://github.com/GCTC-NTGC/TalentCloud/blob/dev/.eslintrc.json) is set up to combine React's and Typescripts linting rules (helping to avoid common mistakes), Airbnb's quite rigorous [style guide](https://github.com/airbnb/javascript), and integrates the [Prettier](https://github.com/prettier/prettier) code formatter. We have also customized several linting and formatting rules in [.eslintrc.json](https://github.com/GCTC-NTGC/TalentCloud/blob/dev/.eslintrc.json) and [.prettierrc.json](https://github.com/GCTC-NTGC/TalentCloud/blob/dev/.prettierrc.json).

All the packages and plugins required to run ESLint are part of our npm dev dependencies, so you can run the linter with the following command:
```
npx eslint .\resources\assets\js\**\*.ts .\resources\assets\js\**\*.tsx
```
You may have eslint fix common mistakes and run the code formatter by including the `--fix` option. **It is recommended to always do this before committing code**, to ensure consistent code formatting.
```
npx eslint .\resources\assets\js\**\*.ts .\resources\assets\js\**\*.tsx --fix
```
Alternatively, see below for recommendations on how to have this run automatically in VSCode.

## IDE Integration

Talent Cloud uses [Visual Studio Code](https://code.visualstudio.com/) for a code editor, and in order to enforce standards a settings file has been [committed to the repository.](https://github.com/GCTC-NTGC/TalentCloud/blob/dev/.vscode/settings.json)

### Automatic TypeScript Linting/Formatting
The following extension is recommended:
- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

Add the following to the **User** settings file in Visual Studio Code:
```json
  "eslint.format.enable": true,
  "[typescript]": {
    "editor.defaultFormatter": "dbaeumer.vscode-eslint"
  },
```
The checked-in workspace settings for VSCode already includes the following setting:
```json
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
```
Now, whenever a typescript file is saved, ESLint should run (with fixes and code formatting) automatically.


### Automatic PHP Linting/Formatting

The following extensions are recommended to ensure code standards are displayed correctly:
- [PHP Intelliphense](https://marketplace.visualstudio.com/items?itemName=bmewburn.vscode-intelephense-client)
- [PHP Code Beautifier and Fixer](https://marketplace.visualstudio.com/items?itemName=persoderlind.vscode-phpcbf)
- [PHP Code Sniffer](https://marketplace.visualstudio.com/items?itemName=ikappas.phpcs)

To have access to PHPCBF options (right click > Format Document), the following should be added to the **User** settings file in Visual Studio Code:
```json
  "phpcbf.standard": "[/Absolute/Path/To]/TalentCloud/ruleset.xml",
  "phpcbf.executablePath": "./vendor/bin/phpcbf",
  "[php]": {
    "editor.defaultFormatter": "persoderlind.vscode-phpcbf",
  },
```
On Windows, the paths must be formatted slightly differently:
```json
  "phpcbf.standard": "[\\Absolute\\Path\\To]\\TalentCloud\\ruleset.xml",
  "phpcbf.executablePath": ".\\vendor\\bin\\phpcbf.bat",  
```
**_Note:_** The path to the PHPCBF standard must be absolute for the extension to work.

In order to add automatic formatting on save, the following can be added instead:
```json
  "phpcbf.standard": "[/Absolute/Path/To]/TalentCloud/ruleset.xml",
  "phpcbf.executablePath": "./vendor/bin/phpcbf",
  "phpcbf.onsave": true,
  "[php]": {
    "editor.defaultFormatter": "persoderlind.vscode-phpcbf",
    "editor.formatOnSave": true
  },
```

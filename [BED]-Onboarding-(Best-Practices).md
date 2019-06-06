# Back-end Onboarding - Best Practices

[PHP Standards](https://github.com/GCTC-NTGC/TalentCloud/wiki/%5BBED%5D-Onboarding-(Best-Practices)#php-standards) **|** [IDE Integration](https://github.com/GCTC-NTGC/TalentCloud/wiki/%5BBED%5D-Onboarding-(Best-Practices)#ide-integration)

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

## IDE Integration

Talent Cloud uses [Visual Studio Code](https://code.visualstudio.com/) for a code editor, and in order to enforce standards a settings file has been [committed to the repository.](https://github.com/GCTC-NTGC/TalentCloud/blob/dev/.vscode/settings.json)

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
On Windows, the formatting may need to be slightly different:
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
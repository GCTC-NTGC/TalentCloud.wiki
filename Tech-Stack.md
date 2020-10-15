# The Tech Stack

## Summary

These are the most important software, frameworks, and languages that make up Talent Cloud:
- [Nginx](https://www.nginx.com/resources/wiki/)
- [PHP](https://www.php.net/docs.php)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [Laravel](https://laravel.com/docs/)
- [Twig](https://twig.symfony.com/)
- [React](https://reactjs.org/docs)
- [TypeScript](https://www.typescriptlang.org/)
- [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [SASS](https://sass-lang.com/)

## More Details

The server runs using Nginx and PHP, with a Postgres database. Config files for Nginx and PHP, and initialization scripts for the database, can be found in the `/etc` folder. (The decision to use Nginx and Postgres over alternatives was mostly based on technicalities of the GoC server hosting environment.)

The server backend uses the [Laravel framework](https://laravel.com/docs/), a popular PHP server framework which provides a lot of functionality out of the box, and opinionated patterns to follow. It has determined the overall folder structure of the project.

Static HTML pages are built with [Twig](https://twig.symfony.com/), a templating engine. They are found at `/resources/views`, and have the `.html.twig` file ending.

More complicated/interactive pages are built are built with [React](https://reactjs.org/docs), a front-end javascript framework. These are written in [TypeScript](https://www.typescriptlang.org/), and stored at `/resources/assets/js`. 

Some pages built with Twig include scripts written in vanilla [Javascript](https://developer.mozilla.org/en-US/docs/Web/JavaScript), found at `/resources/assets/js`. These are mostly older files, as we have moved away from vanilla JS in favour of TypeScript.

Our stylesheets are written in [SASS](https://sass-lang.com/), a more powerful alternative to CSS. They are stored at `/resources/assets/sass`.
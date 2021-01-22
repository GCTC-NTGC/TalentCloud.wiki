## Introduction

Welcome to the Talent Cloud wiki!

Talent Cloud is an experimental platform trying to improve hiring and talent mobility within the Government of Canada. It is entirely open source. This wiki will help explain how to develop for and contribute to the project.

## Getting Started

### Installation
The first step will be to host an instance of the Talent Cloud server locally, to test your changes.

#### Docker
If you're interested in running everything in Docker containers, check out out our [tc-docker repository](https://github.com/GCTC-NTGC/tc-docker) and README. 

#### Everything Local
If you want to install and run all the software locally (which may improve performance) please reference [this README](https://github.com/GCTC-NTGC/TalentCloud/blob/dev/README-local.md).

### Code Standards
Next, check our [coding style guide](https://github.com/GCTC-NTGC/TalentCloud/wiki/Coding-Style-Guide).

We recommend using [Visual Studio Code](https://code.visualstudio.com/) as your code editor. The team can recommend many useful extensions, and we use a workspace settings file to help keep code consistent.

If you use the recommended VS Code, the style guide will also help you set up linting and automated formatting.

### Exploring the Site
Once you have the site running locally, [this document](https://github.com/GCTC-NTGC/TalentCloud/wiki/Getting-Started-with-the-UI) will help you understand the various high-level features of the site.

### Automated tests
See [this document](https://github.com/GCTC-NTGC/TalentCloud/wiki/Testing-Guide) on how and when to write automated tests.

## Site Details

[The Tech Stack](https://github.com/GCTC-NTGC/TalentCloud/wiki/Tech-Stack) Explains the most important software, frameworks and languages used for Talent Cloud.

[Resource Compilation](https://github.com/GCTC-NTGC/TalentCloud/wiki/Resource-Compilation) How to ensure new ts files and scss files are bundled into the public folder.

[Writing Performant Queries](https://github.com/GCTC-NTGC/TalentCloud/wiki/Writing-performant-queries) Tips and Tricks on writing performant database queries, and finding problematic ones.

### Pending documentation

[Data Model](#site-details) TODO: Explain Eloquent, how models are repeated in models/types.ts. Relations. Critical pieces of data model: user/manager/applicant/hr, JobPoster, Application, Skills, Criteria? 

[Database](#site-details) TODO: How to edit, create tables (migrations). Polymorphic relations.

[Testing](#site-details) TODO: jest,phpunit,testcafe. When to write tests. When to run tests.

[Debugging](#site-details) TODO: How to use debugbar, add logs in php. Where to read logs. console.log, storybook. Frontend debuging?

[Events](#site-details) TODO: How to use laravel events to trigger things. Examples

[Scheduled jobs](#site-details) TODO: How to use laravel to run jobs at certain times. What we use it for

[How a page is rendered](#site-details) TODO: Router / controller / twig / react. 

[How to create a twig template](#site-details) TODO: Passing data from controllers. When/how to use View Composers. Where we ARE using view composers.

[React guide](#site-details) TODO: Best practices for react components. Hooks. Redux for state from api. Mini-spas. routes file. Router. queries.ts. Redux guide. Formik guide. Storybook.

[Laravel Guide](#site-details) TODO: Highlight of Laravel features we're using.

[Talent Cloud Features](#site-details) TODO: Details on our Skill Model, on how Jobs are worked on / status changed, the HR / Manager comment feed, when do we send emails. Maybe this should be split by portal.

[Authentication](#site-details) TODO: Default Laravel model. Our changes to middleware. How 2-factor works. How API auth works.

[Authorization Models](#site-details) TODO: permissions

[Admin Guide](#site-details) TODO: How to edit/add pages to Admin portal? Common gotchas?

## Resources

### VS Code Extensions
* [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)

### Useful software
* [Postico](https://eggerapps.at/postico/)

### Recommended reading
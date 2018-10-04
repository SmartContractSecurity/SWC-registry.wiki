### Contents:
* Description & Notes
* Local setup
* Deploy to GitHub pages
* Update production website
* Docusaurus customizations

***
## Description & Notes:
- [Docusaurus](https://docusaurus.io/docs/en/doc-markdown) - open source website generation tool. Built using React JS.
- Branches:   
Branches     | Description
-------------|-------------
**master**   | SWC docs location
**website**  | Docusaurus app location
**gh-pages** | Static website location

***
## Local setup
Make sure you have node (setup nvm).   
Version which was used for document and website:
- yarn@1.7.0
- node@8.11.3

**Setup**   
1. Clone repository
2. Switch to **website** branch
3. Run `$ yarn install`
4. Run `$ yarn run content` - populate website content
5. Run `$ yarn start`
***

## Deploy to GitHub pages
### Setup repository
### Setup Circle CI
### Build website

***

## Update production website
In order to update website make this actions:
1. Merge **master** branch to **website**
2. Circle CI trigger workflow:
    * 2.1. install docusaurus dependencies
    * 2.2. build static website
    * 2.3 deploy to gh-pages (using credentials from env: **GIT_USER**, **GIT_TOKEN**)

***

## Docusaurus customizations
Some requirements required things which was limited by Docusaurus.

### SWC homepage table
### Documents sidebar
### SWC Document contract samples
### Code line numbers
### SWC doc titles


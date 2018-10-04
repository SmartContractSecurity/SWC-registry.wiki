## Description:
### Website generation tool:
[Docusaurus](https://docusaurus.io/docs/en/doc-markdown) - open source website generation tool. Built using React JS.

### GitHub pages

### Branches:
Branches | description
---------|-------------
**master** | SWC docs location
**website** | Docusaurus app location
**gh-pages** | Static website location


## How to update website
In order to update website make this actions:
1. Merge **master** branch to **website**
2. Circle CI trigger workflow:
    * 2.1. install docusaurus dependencies
    * 2.2. build static website
    * 2.3 deploy to gh-pages (using credentials from env: **GIT_USER**, **GIT_TOKEN**)

## Docusaurus customization
Some requirements required things which was limited by Docusaurus.

### SWC homepage table
### Documents sidebar
### SWC Document contract samples
### Code line numbers
### SWC doc titles


[https://codeburst.io/https-chidume-nnamdi-com-npm-module-in-typescript-12b3b22f0724](https://codeburst.io/https-chidume-nnamdi-com-npm-module-in-typescript-12b3b22f0724)

### Clone Git locally
`git clone https://github.com/seedsquare/xolor-names.git`

#### Initalise a npm package - creates package.json
`npm init`

#### Install Typescript globally (-g global | -D ?)
`npm i -g typescript -D`
`npm i -g typings -D`

#### Create tsconfig
`./node_modules/.bin/tsc --init`

#### Writing our Node module
create a lib folder and a index.ts file inside of it.

`mkdir lib && touch index.ts`

We will need the help of a npm module pluralize, so lets pull it into the show
`npm i pluralize -S`

Paste the following into index.ts
`import * as pluralize from 'pluralize'`
`/**`
`* @Method: Returns the plural form of any noun.`
`* @Param {string}`
`* @Return {string}`
`*/`
`export function getPlural (str: any) : string {`
  `return pluralize.plural(str)`
`}`

Now run the following to resolve your IDE type errors:
`npm i @types/pluralize -D`

These pulls the definition files and place it in the @types folder in our node_modules folder. You’ll notice that after pulling in the definition files the errors are gone.

#### Install Typedoc
`npm i -D typedoc`
package.json script --> "doc": "typedoc — out doc src/index.ts"

#### Building our project
We will modify our package.json to include script that builds our code

`{`
  `"name": "xolor-names",`
  `"version": "1.0.0",`
  `"description": "A Node.js module that returns an array of color names given the their color code equivalent.",`
  `"main": "index.js",`
  `"directories": {`
    `"doc": "doc",`
    `"test": "test"`
  `},`
  `"dependencies": {`
    `"pluralize": "^7.0.0"`
  `},`
  `"devDependencies": {`
    `"@types/pluralize": "0.0.28",`
    `"typedoc": "^0.11.1",`
    `"typescript": "^2.8.1"`
  `},`
  `"scripts": {`
    `"build": "tsc",`
    `"test": "echo \"Error: no test specified\" && exit 1",`
    `"doc": "typedoc — out doc src/index.ts"`
  `},`
  `"repository": {`
    `"type": "git",`
    `"url": "https://github.com/seedsquare/xolor-names.git"`
  `},`
  `"keywords": ["color", "color-names", "color names"],`
  `"author": "Steve McCormack <stevomccormack@live.com>",`
  `"license": "ISC",`
  `"bugs": {`
    `"url": "https://github.com/seedsquare/xolor-names/issues"`
  `},`
  `"homepage": "https://github.com/seedsquare/xolor-names#readme"`
`}`

We can run
`npm run build`

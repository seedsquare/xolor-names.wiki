[https://codeburst.io/https-chidume-nnamdi-com-npm-module-in-typescript-12b3b22f0724](https://codeburst.io/https-chidume-nnamdi-com-npm-module-in-typescript-12b3b22f0724)

### Clone Git locally
git clone https://github.com/seedsquare/xolor-names.git

#### Initalise a npm package - creates package.json
npm init

#### Install Typescript globally (-g global | -D ?)
npm i -g typescript -D
npm i -g typings -D

#### Create tsconfig
./node_modules/.bin/tsc --init

#### Install Typedoc
npm i -D typedoc
package.json script --> "doc": "typedoc — out doc src/index.ts"
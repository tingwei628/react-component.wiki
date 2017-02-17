See the right-hand side content!

## Questions
- [ESlint plugin react problem](https://github.com/yannickcr/eslint-plugin-react/issues/447)

- [How to use umd with webpack](https://github.com/zhengweikeng/blog/issues/10)

## travis.yml template

>cache node_modules which can improve the building speed

>This is just a sketch of template, not correct !

```
language node_js
node_js:
  - "4"
cache:
  directories:
    - $HOME/.cache/npm
    - node_modules

before_install:
  -
install:
  - npm install coverage --ignore-installed
  - npm install

script:
  - coverage run manage.js test

```
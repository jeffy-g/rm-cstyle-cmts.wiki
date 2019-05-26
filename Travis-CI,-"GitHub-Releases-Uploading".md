# About Travis CI, "GitHub Releases Uploading"
[GitHub Releases Uploading](https://docs.travis-ci.com/user/deployment/releases/)

  `@2017-9-16 21:59:08`

#### Install Travis Client (see https://github.com/travis-ci/travis.rb
```sh
>gem install travis -v 1.8.8 --no-rdoc --no-ri # etc...
```
#### Go to working directory and login to travis(by github username and pass word

```sh
>travis login
```

#### With setup command, create a template required for deplopy in .travis.yml (answer some questions)

```sh
>travis setup releases
```

> I created a Personal access tokens, I was about to get misunderstood about what, web search,  
> currently(?) Setup releases command seemed to automatically add Personal access tokens.

 * github, own account -> You should be able to see token created in Personal access tokens.

#### After that, complete the script necessary for deploy in .travis.yml...

> In this project it became the following form.

```yml
...

before_deploy:
    - cd ./dist
    - zip -r ../rm-cstyle-cmts-$TRAVIS_TAG.zip *
    - tar czf ../rm-cstyle-cmts-$TRAVIS_TAG.tar.gz *
    - cd ..

deploy:
  provider: releases
  skip_cleanup: true
  api_key:
    secure: <encrypted key>
  file:
    - $TRAVIS_BUILD_DIR/rm-cstyle-cmts-$TRAVIS_TAG.zip
    - $TRAVIS_BUILD_DIR/rm-cstyle-cmts-$TRAVIS_TAG.tar.gz
  on:
    repo: jeffy-g/rm-cstyle-cmts
    all_branches: true
    tags: true
```

### `@2019-5-26 10:27:47` added

 + この command も使用可能です.

```sh
> travis encrypt "<GITHUB PASSWORD>" --add deploy.password
```

```yml
deploy:
  provider: releases
  user: jeffy-g
  password: "<GITHUB PASSWORD>"  # <- replace by travis client
  file: "FILE TO UPLOAD"
  skip_cleanup: true
  on:
    tags: true
```

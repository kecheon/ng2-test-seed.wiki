포크하고 클론해서 테스트런 했더니 fail이 나와서 고쳤다.

다음은 트위터 붙스트랩을 붙여보자.
[ng2-bootstrap](https://github.com/valor-software/angular2-quickstart)
```
$ npm install ng2-bootstrap --save
```
Add map for moment.js and ng2-bootstrap in system.js config
```
    'moment': 'node_modules/moment/moment.js',
    'ng2-bootstrap/ng2-bootstrap': 'node_modules/ng2-bootstrap/bundles/ng2-bootstrap.umd.js',
```

[NgModule의 필요성](https://auth0.com/blog/angular-2-ngmodules/)
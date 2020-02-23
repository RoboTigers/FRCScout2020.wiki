Create an account locally or on Heroku using the AuthService like so inside a node monitor:

```javascript
heroku run bash

node

> var AuthService = require('./services/auth_service.js')

> AuthService.SignUp('mgerrior', 'foobar', 'admin').then(() => { console.log('Account created'); });
```

For local dev add a secret to **.env** by copying/pasting a key from https://randomkeygen.com/ (I used one of the CodeIgniter Encryption Keys):

`APPLICATION_SECRET=SgkT5ZE7UHTTuFuWwwCRaFoujqx5kiNr`

`heroku config:set APPLICATION_SECRET=SgkT5ZE7UHTTuFuWwwCRaFoujqx5kiNr`


Create an account locally or on Heroku using the AuthService like so:

```javascript
var AuthService = require('./services/auth_service.js')

AuthService.SignUp('mgerrior', 'foobar', 'admin').then(() => { console.log('Account created'); });
```
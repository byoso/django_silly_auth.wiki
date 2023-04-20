## Error messages format

All the error messages provided by DSA follow the same pattern.

**e.g**
```js
{
    "username": [
        "A username can not include '@'."
    ],
    "password": [
        "This password is too short. A password must contain at least 8 characters.",
        "This password is too common."
    ]
}

```
An error message object contains some topics (here 'username' and 'password'), each topic have a list containing the actual errors.

## Handle it with axios

### Minimalist example with vue.js and axios

**js**
```js
export default {
  name: 'LoginView',
  data() {
    return {
      credential: '',
      password: '',
      errors: [],
    }
  },
  methods: {
    onSubmit() {
      this.errors = []; // re-init the errors
      axios.post('auth/token/login/', {
        credential: this.credential,
        password: this.password,
      })
      .then(response => {
        this.servers = response.data;
        this.$store.commit('setToken', response.data.auth_token);
      })
      .catch(error => {
      this.errors.push(error.response.data);
      });
    },
  },
}

```
In the html part, the data values 'credential' and 'password' are used via v-model.


**html**
```html

    <div v-if="errors.length">
      <ul>
        <li v-for="error in Object.values(errors[0])" :key="error" style="color: red;">
          {{ error[0] }}
        </li>
      </ul>
    </div>

```



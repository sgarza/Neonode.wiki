Authentication with Passport, Users Model, Users Restful Controller Example
------------------------------------------------------------------------

#### Start a new Neonode project, in this example the project is called "testo"

    # neonode --init


    # cd testo

#### Install knex as a global npm module to generate database migrations

    # npm install -g knex

#### Initialize knex, this will create a *knexfile.js* in the root directory of the testo application
	
	# knex init

#### Edit the knexfile.js, in this example I'm connecting to a local Postgres database without password.

```javascript
    module.exports = {
      development: {
        client: 'postgresql',
        connection: {
          database: 'testo',
          user:     'sgarza',
          password: ''
        },
        pool: {
          min: 2,
          max: 10
        },
        migrations: {
          tableName: 'knex_migrations'
        }
      }
    };
```

#### Now lets create a migration file for the Users table

    # knex migrate:make create_users
    
    >>Created Migration: >>testo/migrations/20150306104657_create_users.js


#### Edit the newly created file 
(./migrations/20150306104657_create_users.js)

```javascript
    'use strict';
    
    exports.up = function(knex, Promise) {
      return Promise.all([
        knex.schema.createTable('Users', function(t) {
          t.increments('id').primary();
          t.string('name', 510).defaultTo(null);
          t.string('email').index().unique();
          t.string('password', 510);
          t.dateTime('createdAt');
          t.dateTime('updatedAt');
        })
      ]);
    
    };
    
    exports.down = function(knex, Promise) {
      return Promise.all([
        knex.schema.dropTable('Users')
      ]);
    };
```

#### Now run the migrations

    # knex migrate:latest
    
    >>Batch 1 run: 1 migrations
    >>testo/migrations/20150306104657_create_users.js

You can check your database to se if the Users table and knex_migrations table were created

#### Lets now edit Neonode's global config file

    # cp config/config-example.js config/config.js


Enable Redis, Passport, set a sessionKey and the sessionSecret. It should look something like this:

```javascript
    var config = {
      appName : 'Testo',
      environment : process.env.NODE_ENV || 'development',
      logFile : './log/all.log',
      database : {
        client      : 'pg',
        logQuerys   : true,
        development : "postgres://sgarza@localhost/testo",
        production  :  ""
      },
      port            : process.env.PORT || 3000,
      enableLithium   : false,
      enableHashids   : false, // https://github.com/hashids/
      enablePassport  : true,
      sessionKey      : 'session',
      sessionSecret   : 'noUnicornsHere',
      enableRedis     : true,
      siteUrl : {
        production: '',
        development : 'http://localhost:3000'
      }
    }
    
    module.exports = config;
```

#### Create Neonode Users Model

    # neonode --create model
    
    >>Neonode: : Whats the model name?:  (Users) Users
    >>Creating ./models/User.js Model

Edit *./models/User.js*

```javascript
    var User = Class('User').inherits(Model)({
    
      validations : {
        email : {
          email : {
            message : 'Invalid email.'
          },
          length : {
            maximum : 255,
            tooLong : "Email can't have more than %{count} characters."
          }
        }
      },
    
      all : function(callback) {
        application.db('Users')
          .exec(callback)
      },
    
      findBy : function(property, value, callback) {
        property = property || 'id';
    
        application.db('Users')
          .where(property, value)
          .exec(callback)
    
      },
    
      findById : function(id, callback) {
        application.db('Users')
          .where('id', id)
          .exec(function(err, result) {
            if (err) {callback(err)};
    
            result = result[0];
    
            callback(null, result);
          });
    
      },
    
      prototype : {
        id                : null,
        email             : null,
        password          : null,
        name              : null,
        token             : null,
        createdAt         : null,
        updatedAt         : null,
    
        _create : function _create(callback) {
          var model = this;
          model.createdAt = new Date();
          model.updatedAt = new Date();
    
          var record = model;
    
          delete record.eventListeners;
    
          logger.log('Creating', record)
    
          application.db('Users')
            .insert(record)
            .returning('id')
            .exec(callback);
        },
    
        _update : function _update(callback) {
          var model = this;
    
          var id = model.id;
    
          delete model.id;
          delete model.createdAt;
    
          var record = model;
    
          delete record.eventListeners;
    
          model.updatedAt = new Date();
    
          application.db('Users')
            .where('id', id)
            .update(record)
            .returning('id')
            .exec(callback);
        },
    
        setPassword : function setPassword(password) {
          var model = this;
    
          model.password = bcrypt.hashSync(password, bcrypt.genSaltSync(8), null);
    
          return model.password;
        },
    
        isValidPassword : function isValidPassword(password) {
          var model = this;
    
          return bcrypt.compareSync(password, model.password);
        },
    
        _destroy : function _destroy(callback) {
          var model = this;
    
          application.db('Users')
            .where('id', model.id)
            .del()
            .exec(callback);
        }
      }
    });
    
    module.exports = User;
```


#### Create the Users Restful Controller

    # neonode --create controller
    
    >>Neonode: : Whats the model Controller?:  (Users) Users
    >>Neonode: : Is it Restful?:  (no) yes
    >>Creating ./controllers/UsersController.js
    >>Done

Edit *./controllers/UsersController.js*

```javascript
    var UsersController = Class('UsersController').inherits(RestfulController)({
      prototype : {
        index : function index(req, res) {
          User.all(function(err, users) {
            if (err) {
              return res.status(500).send(err);
            }
    
            res.render('users/index.html', {layout : 'application', users: users});
          });
        },
    
        show : function show(req, res) {
          User.findById(req.params.id, function(err, user) {
            if (err) {
              return res.status(500).send(err);
            }
    
            res.render('users/show.html', {layout : 'application', user : user});
          });
        },
    
        new : function(req, res) {
          res.render('users/new.html');
        },
    
        create : function create(req, res) {
          User.findBy('email', req.body.email, function(err, existingUser) {
            if (err) {
              return res.status(500).send(err);
            }
    
            if (existingUser.length !== 0) {
              return res.redirect('/users');
            } else {
              var userInstance = new User(req.body);
    
              var originalPassword = userInstance.password;
    
              userInstance.setPassword(userInstance.password);
    
              userInstance.save(function(err, user) {
                if (err) {
                  return res.status(500).send(err);
                }
    
                res.redirect('/user/' + user[0]);
              });
            }
          });
        },
    
        edit : function edit(req, res) {
          User.findById(req.params.id, function(err, user) {
            if (err) {
              return res.status(500).send(err);
            }
    
            if (user.length === 0) {
              return res.status(404).send('Not Found');
            }
    
            res.render('users/edit.html', {layout : 'application', user : user});
          });
        },
    
        update : function update(req, res) {
          var userData = req.body;
    
          userData.id = req.params.id;
    
          var user = new User(userData);
    
          if (userData.password) {
            user.setPassword(userData.password);
          }
    
          user.save(function(err, result) {
            if (err) {
              return res.status(500).send(err);
            }
    
            res.redirect('/user/' + result[0]);
          });
        },
    
        destroy : function destroy(req, res) {
          User.findById(req.params.id, function(err, result) {
            if (err) {
              return res.status(500).send(err);
            }
    
            var user = new User(result);
    
            user.destroy(function(err, data) {
              if (err) {
                return res.status(500).send(err);
              }
    
              res.redirect('/users');
            })
          });
        }
      }
    });
    
    module.exports = new UsersController();
```


#### Create the files for the users views

    # mkdir views/users
    
    # touch views/users/index.html
    # touch views/users/edit.html
    # touch views/users/new.html
    # touch views/users/show.html

Edit *views/users/index.html*
```html
    <% users.forEach(function(user) { %>
        <p><a href="/user/<%= user.id %>"><%= user.name %></a> <span class="edit"><a href="/user/<%= user.id %>/edit">edit</a> - <a href="/user/<%= user.id %>/delete">delete</a></p>
    <% }) %>

    <a href="/users/new">Create new user</a>
```

Edit *views/users/new.html*

```html
    <p>User Name : <%= user.name %></p>
    <p>Email : <%= user.email %></p>
```

Edit *views/users/new.html*

```html
    <h3>New user</h3>
    <form method="post" action="/user">
        <input type="text" name="name" placeholder="name" /><br />
        <input type="text" name="email" placeholder="email" /> <br />
        <input type="password" name="password" placeholder="password" /><br />
        <input type="hidden" name="_csrf" value="<%= csrfToken %>" />
        <button>Create User</button>
    </form>
```

Edit *views/users/new.html*

```html
    <h3>Edit user</h3>
    <form method="post" action="/user/<%= user.id %>">
        <input type="text" name="name" placeholder="name" value="<%= user.name %>"/><br />
        <input type="text" name="email" placeholder="email" value="<%= user.email %>" /> <br />
        <input type="password" name="password" placeholder="password" /><br />
        <input type="hidden" name="_csrf" value="<%= csrfToken %>" />
        <button>Edit User</button>
    </form>
```

#### Edit *HomeController.js* to add the route and the method to show the login form.

```javascript
    var HomeController = Class('HomeController')({
      prototype : {
        init : function (){
          this._initRouter();
          return this;
        },
    
        _initRouter : function() {
          application.router.route('/')
            .get(this.index);
    
          application.router.route('/login')
            .get(this.login);
        },
    
        index : function(req, res) {
          res.render('home/index.html', {layout : 'application', posts : ["1", "2", "3", "4", "5"]});
        },
    
        login : function(req, res) {
          res.render('home/login.html', {layout : 'application'});
        },
      }
    });
    
    module.exports = new HomeController();
```

#### Create the login view in  *views/home/login.html*

```html
    <h3>Login Form</h3>
    <form method="post" action="/login">
      <input placeholder="email" type="email" name="email" autofocus /> <br />
      <input placeholder="password" type="password" name="password" /> <br />
      <input type="hidden" name="_csrf" value="<%= csrfToken %>" />
    
      <button>Login</button>
    
    </form>
```

#### Create the Login Controller

    # neonode --create controller
    
    >>Neonode: : Whats the model Controller?:  (Users) Login
    >>Neonode: : Is it Restful?:  (no)
    >>Creating ./controllers/LoginController.js

Edit the LoginController to add the route and method to handle the request from the login view and a logout route *./controllers/LoginController.js*

```javascript
    var LoginController = Class('LoginController')({
      prototype : {
        init : function (){
          this._initRouter();
          return this;
        },
    
        _initRouter : function() {
          application.router.route('/login')
            .post(this.login);
    
          application.router.route('/logout')
            .get(this.logout);
        },
    
        login : function(req, res, next) {
          passport.authenticate('local-login', function(err, user, info) {
            if (err) { return next(err); }
    
            if (!user) {
              // Wrong password
              return res.redirect('/login');
            }
    
            req.session.cookie.expires = new Date(Date.now() + 3600000 * 24 * 365);
    
            req.logIn(user, function(err) {
              if (err) { return next(err); }
    
              // Success
              return res.redirect('/');
            });
    
          })(req, res, next);
        },
    
        logout : function(req, res) {
          req.session.destroy();
          res.redirect('/');
        }
      }
    });
    
    module.exports = new LoginController();
```

#### Run the app

Run webpack to compile the assets:

    # webpack -d

Be sure that redis is running

    # redis-server

Start the server

    node bin/server.js


Open http://localhost:3000/users and create a new user.

Open http://localhost:3000/login and test your credentials,  if everything goes well it will redirect you to '/'.


**Download the code for this example here [https://github.com/sgarza/testo](https://github.com/sgarza/testo)**
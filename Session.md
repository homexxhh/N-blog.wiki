在Openshift上部署，更改session的保存方式：
```Javescript
var session = require('express-session');
var MongoStore = require('connect-mongo')(session);

app.use(session({
    secret: 'myblog',
    saveUninitialized: false, // don't create session until something stored
    resave: false, //don't save session if unmodified
    store: new MongoStore({
        url: settings.dbUrl
    })
}));

//代码原型：
app.use(session({
    store: new MongoStore({
        url: 'mongodb://user12345:foobar@localhost/test-app?authSource=admins&w=1',
        mongoOptions: advancedOptions // See below for details
    })
}));
```

参考connect-mongo的官方库指引：
https://github.com/kcbanner/connect-mongo

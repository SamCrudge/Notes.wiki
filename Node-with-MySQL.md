# Node with Mysql
> learning the cool shit.

Installing package for MySql 
>not normally used with node.

1. npm install mysql
2. require it var mysql = require('mysql');
2. make connection 
const connection = mysql.createConnection( {
    host: '127.0.0.1',
    user: 'root',
    password: 'password',
    database: 'collectionapp'
});
3. make query 
app.get('/', (req, res) => {
    connection.connect();
    connection.query('SELECT * FROM `bread`;', (error, results, fields) => {
        res.json({data: results});
    });
});
to get ID from URL Params 
app.get('/cars/:id', (req, res) => {
    let id = req.params.id;
    connection.connect();
    connection.query(`SELECT * FROM \`cars\` WHERE \`id\` = ${id};`, (error, results, fields) => {
        res.json({data: results});
    })
});
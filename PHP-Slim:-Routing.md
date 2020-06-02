# Routing

```
// without routing
www.domain.com/ -> /index.php
www.domain.com/about/ -> /about/index.php
www.domain.com/property/5 -> /property/5/index.php
www.domain.com/property?id=5 -> /property/index.php
// with routing
www.domain.com/ -> /index.php
www.domain.com/about/ -> /index.php
www.domain.com/property/5 -> /index.php
www.domain.com/property?id=5 -> /index.php
```

```
$app->get('/property[/{id}]', function(Request $request, Response $response, array $args) {
        var_dump($args['id']);
        echo 'this is mikes example';
        return $response;
    });
```


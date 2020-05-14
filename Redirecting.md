# Redirecting

* it counts as a view.
You always have to return the response.
```
return $response->withHeader('location', '/placeToRedirectTo');
```
reirects to a page you've already defined.
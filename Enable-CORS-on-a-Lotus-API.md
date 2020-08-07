For our extension to be able to make requests to Lotus API we need it to have CORS enabled.

We can do that easily by adding a reverse proxy layer that adds the required headers to the API responses.

This tutorial assumes your Lotus API is listening on port `1234` and you want your CORS enabled API to listen on port `80`, you can change those numbers on the config file as you want to get the expected result.

[Caddy](http://caddyserver.com/) can do that and is really easy to set up:

1. [Install Caddy](https://caddyserver.com/docs/download) on the machine running the Lotus instance
2. Go to Caddy's config folder `cd /etc/caddy`
3. Edit/create a file called `Caddyfile` and insert the following (erase anything else):

```
:80

@options {
        method OPTIONS
}

handle @options {
        header Access-Control-Allow-Origin *
        header Access-Control-Allow-Headers *
        header Access-Control-Request-Method *
        header Access-Control-Allow-Credentials true
        respond 204
}

reverse_proxy localhost:1234 {
        header_down Access-Control-Allow-Origin *
        header_down Access-Control-Allow-Headers *
        header_down Access-Control-Request-Method *
        header_down Access-Control-Allow-Credentials true
}
```

4. Reload Caddy configuration `sudo caddy reload`
5. Done!
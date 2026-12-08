# Reverse proxies

You can place a reverse proxy, such as a content delivery network or a web application firewall, in front of the custom domain of a tenant. The reverse proxy receives the requests of your users and forwards them to TF Platform.

## Requirements

* **Use HTTPS from end to end.** The connection from the user to the proxy and from the proxy to TF Platform must both use TLS.
* **Keep the host name.** The proxy must forward the original host name of your custom domain, because TF Platform uses it to route the request to the right tenant.
* **Don't cache sign-in traffic.** Exclude the sign-in, token and session endpoints from caching.
* **Don't change the content of requests and responses** to the identity endpoints, such as cookies, redirects and headers.

## Guides

* [Cloudflare as reverse proxy](cloudflare-as-reverse-proxy.md)

## Related

* [Configure custom domain](../configure-custom-domain.md)
* [TLS/SSL support](../certificates/tls-ssl-support.md)

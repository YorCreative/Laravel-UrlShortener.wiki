## Breaking Changes

### Short URL Tracing

You will need to run migrations to pull in the new table `short_url_tracings` which relates over to `short_urls`. 

This change was done to add support for hidden UTM tracking on Short Urls. 

See Related Changes:

[ShortUrlTracing Model](https://github.com/YorCreative/Laravel-UrlShortener/pull/12/files#diff-b2f52139477e695a9765f7327fad8a1f2bfa02c465b4a99d37ad89047759f532R9)

[ShortUrlTracing Migration](https://github.com/YorCreative/Laravel-UrlShortener/pull/12/files#diff-92f6679c5524479efc6f6c4a0798c5d05055cb77ac737b64e663a9ddab652d1aR7)


## Low Impact Changes

### UrlService

Added some eager loading when retrieving Short Urls using the following methods.

- `findByIdentifier(string $identifier)` [See changes here](https://github.com/YorCreative/Laravel-UrlShortener/pull/12/files#diff-e3d70b8670f4462d1cb4626064e7ca49a7415f524742ed800b3c688a2d512128R129)
- `findByHash(string $hash)` [See changes here](https://github.com/YorCreative/Laravel-UrlShortener/pull/12/files#diff-e3d70b8670f4462d1cb4626064e7ca49a7415f524742ed800b3c688a2d512128R46)
- `findByPlainText(string $plain_text)` [See changes here](https://github.com/YorCreative/Laravel-UrlShortener/pull/12/files#diff-e3d70b8670f4462d1cb4626064e7ca49a7415f524742ed800b3c688a2d512128R63)

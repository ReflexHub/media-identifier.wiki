When instantiating a **`MediaIdentifier`**, you can pass in some options - all of which, apart from `api_keys`, are optional:

```js
{
    // REQUIRED
    "api_keys" : {
        "tmdb" : "api-key-for-the-movie-database"
    },
    // OPTIONAL
    "remove_terms" : ["extra", "terms", "to", "remove", "from", "file", "names"],
    "extension_names" : ["extra", "file", "extensions"]
}
```

**`MediaIdentifier`** already does a pretty good job with removing terms from file names, however you can specify more if you think it is lacking.

You should note that after instantiating a client, you can not later add an API key - this must be done when instantiating.
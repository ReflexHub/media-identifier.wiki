To reduce the amount of API requests, media-identifier will cache data it finds from previous requests.

One central cache is created, `tmdb.data.cache.json`, which maps TMDB IDs to the data of the ID. The TV and Movie caches then refer to the IDs rather than the data to reduce file size from repeated results.
### Movies

1) The identifier **checks to see if the media has metadata.** If it does, it will try to immediately scrape from its sources using that metadata. If it fails or if it doesn't have any metadata, it progresses to the next step.`

2) If this fails, the identifier tries to identify **based on filename** (see [naming conventions](https://github.com/ReflexHub/media-identifier/wiki/Media-Naming-Conventions)). It will try to clean the file name first, and then try to focus in on keywords, such as the movie's, series's, or music's title.

3) Now the identifier **scrapes online** from the data it has extracted. If a match is not found, the identifier will return `null` and it would mean a bigger input on the end-user's behalf to try and identify the file.

### TV

1) The identifier first tries to the find the series's name from the filename. Once it comes to something it thinks is reasonable, it then progresses to search it on TMDB. If there is a result, we move to step 2, otherwise we exit.

2) We now look for the `series/episode` pattern in the filename, normally `S01E01` (see [naming conventions](https://github.com/ReflexHub/media-identifier/wiki/Media-Naming-Conventions)). If the filename does not contain this, we exit. If it does contain this, we try to find it on TMDB, if there is a result we move to step 3.

3) We now have a good result, and can use it. We also cache the series information as well as the episode's information for future reference and to reduce API requests.
The identification process ideally works like so:

1) The identifier **checks to see if the media has metadata.** If it does, it will try to immediately scrape from its sources using that metadata. If it fails or if it doesn't have any metadata, it progresses to the next step.`

2) If this fails, the identifier tries to identify **based on filename** (see [naming conventions](https://github.com/ReflexHub/media-identifier/wiki/Media-Naming-Conventions)). It will try to clean the file name first, and then try to focus in on keywords, such as the movie's, series's, or music's title.

3) Now the identifier **scrapes online** from the data it has extracted. If a match is not found, the identifier will return `null` and it would mean a bigger input on the end-user's behalf to try and identify the file.
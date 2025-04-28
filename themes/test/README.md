# Hugo Forum Topic #54559

Description: circular call stack detected for rescursive partialCached since 0.146.7

Discussion: <https://discourse.gohugo.io/t/54559>

Details:

Building sites with recursive `partialCached` calls stopped since Hugo 0.146.7 with the following error:

````
Start building sites …
hugo v0.146.7-1ad3d39dc4693434505fc81f91eed57333017e93 windows/amd64 BuildDate=2025-04-22T17:26:42Z VendorInfo=gohugoio

ERROR render of "C:/Daten/Soren/hugo-testing/themes/test/content/_index.md" failed: "C:\Daten\Soren\hugo-testing\themes\test\layouts\_default\all.html:6:61": execute of template failed: template: all.html:6:61: executing "main" at <partialCached "inline/page-walker" . .Path>: error calling partialCached: template: all.html:14:57: executing "partials/inline/page-walker" at <partialCached "inline/page-walker" . .Path>: error calling partialCached: circular call stack detected in partial ""
Built in 41 ms
Error: error building site: render: failed to render pages: render of "/tags" failed: "C:\Daten\Soren\hugo-testing\themes\test\layouts\_default\all.html:6:61": execute of template failed: template: all.html:6:61: executing "main" at <partialCached "inline/page-walker" . .Path>: error calling partialCached: template: all.html:14:57: executing "partials/inline/page-walker" at <partialCached "inline/page-walker" . .Path>: error calling partialCached: circular call stack detected in partial ""
````

It does not seem to make a difference if the called partial is inline or in a separate file.

## Instructions

Clone this branch of the repository and build the site.

```text
git clone --single-branch -b hugo-forum-topic-54559 https://github.com/McShelby/hugo-testing hugo-forum-topic-54559
cd hugo-forum-topic-54559
hugo server
```

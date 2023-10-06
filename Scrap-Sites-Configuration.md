Scrap site definitions are defined in a global JSON file that you specify when you install the tool and run it for the first time.

Inside you will find an empty JSON array (`[]`) in which you can add several objects, each one representing a definition of a scrap site. Each definition has a number of properties which are explained below.

When you call the tool you can specify what definition to use. You can add additional options to complete or modify the definition you chose. Finally, you can also choose to launch all definitions that have enough information to be run.

# Name (`name`)
**REQUIRED**. The definition must have a name.

```
"name": "example"
```

You can start a scrapping a site using its name:

```
> scrap example 
```

# Root URL (`rootUrl`)
A scraping process starts with some URL.

```
"rootUrl": "https://example.com"
```
If the root URL is not given here, the definition is partial and therefore you will need to provide it in the command line:

```
> scrap defWithoutRoot --rootUrl=https://example.com/item/4033
```

# URL Pattern (`urlPattern`)
A [.NET regular expression](https://docs.microsoft.com/en-us/dotnet/standard/base-types/regular-expressions) that will be used to find a job definition when we the tool receives only a root URL in the command line.

Although you can use the full power of regular expressions, usually is more than enough to simply use the host name:

```
  "urlPattern": "example.com"
```

When a URL pattern is in place, you can start scrapping just with an URL that matches the pattern:

```
> scrap https://example.com/item/4033
```

# Adjacency specification (`adjacencyXPath`)
In general terms, the structure of a web site is represented by a directed graph, in which the nodes represent pages and the edges represent a link from node A to node B. We don't want to blindly follow all links in a web page because that could potentially end up walking through most of the Internet. Therefore we need to define exactly which links do we want to follow. This is known as the **adjacency function**.

In **scrap**, the adjacency function is defined with an **XPath expression**. For example, let's say that our target web site has only internal links. Then we can simply use the XPath `//a/@href`.

```
 "adjacencyXPath": "(//*[@id='comicnav']//a[contains(text(), 'Previous')])[1]/@href"
```

If you omit this property, `scrap` will not navigate anywhere and will only process the resources on the root URL.

# Resource specification (`resourceXPath`)
Some of the nodes we walk through will have links to the content we want, or the content itself.

To specify the pieces of the page that will be used as links or text, the method is the same as before: we use an **XPath expression**. For example, let's say we are downloading all the images:

```
 "resourceXPath": "//img/@src"
```

We support prepending an XPath expression with `html:`, e.g. `html://*[@id='comicnav']`, which means that it will return the HTML content.

This property is **REQUIRED** with verbs that need it: `scrap`, `download` and `resources`.

# Resource repository (`resourceRepository`, `type`)
**REQUIRED**. The resource repository is where the resources are stored. Currently there is only one type of repository, `filesystem`, that must be specified:

```
"resourceRepository": {
  "type": "filesystem"
}
```

This property is **REQUIRED** with verbs that need it: `scrap`, `all`, `download` and `resources`.

# Filesystem resource repository

## Root folder (`rootFolder`)
**REQUIRED**. The base folder in which the files will be saved.

## Local file path specification (`pathFragments`)
When we have resource links, we download them and store them in a folder. Therefore we need to define a local path for each of the resources.

This is done by specifying a number of **path fragments**. Each fragment can return a **single string** or an **array of strings** which will then be path-concatenated. If some of these strings is null or empty, it will be discarded.

Each fragment is specified with a full C# expression. This expression will have at its disposal several context and global variables, and also a number of standard namespaces in order to be able to use standard functions, and finally some extension methods that come with `scrap`. Let's first see an example:

```csharp
resourceUrl.CleanSegments()[^1]
```

The segments of an URL without slashes can be obtained by `scrap`'s extension method `CleanSegments()`. So we are combining the destination root folder (as provided in the command line arguments) with some segments of the page URL, and then with a file name that is composed by the last segment of the page URL plus the extension of the resource URL.

The variables and methods available are:

| Name | Type          | Description                                     |
|---|---------------|-------------------------------------------------|
| `page` | `Page`        | Information about the current page.             |
| `page.Uri` | `Page`        | Page URL.                                       |
| `pageIndex` | `int`         | Index of the page in the graph traversal.       |
| `resourceUrl` | `Uri`         | URL of the downloaded resource.                 |
| `resourceIndex` | `int`         | Index of the resource in the page (zero-based). |
| `uri.CleanSegments()` | `string[]`    | Gets the clean segments of an URL.               |
| `page.Content(xpath)` | `string`      | Gets the content of the first match (attribute, text or HTML). FAILS if no matches        |
| `page.ContentOrNull(xpath)` | `string`      | Gets the content of the first match, or `null` if no matches (attribute, text or HTML)        |
| `page.Concat(xpath)` | `string`      | Gets the concatenation of contents of all matches (attribute, text or HTML)        |
| `page.Link(xpath)` | `Uri`         | Gets a link.                                    |
| `page.LinkedDoc(xpath)` | `Task<Page?>` | Gets another page linked from the current one.  |

`LinkedDoc` does not always request the page to the server. `scrap` keeps a cache of the already visited pages, so if we are linking to one of those (which is a usual thing to do), you will not have to wait for the request.

A full example of `pathFragments`:

```json
      {
          "type": "filesystem",
          "rootFolder": "C:\\Users\\ignacio\\",
          "pathFragments": [
            "(await page.LinkedDoc(\"//*[contains(@class, 'back-to-gallery')]//a\")).Content(\"//a[contains(@href, '/gallery/artist')]/text()\")",
            "(await page.LinkedDoc(\"//*[contains(@class, 'back-to-gallery')]//a\")).Content(\"//h1/text()\") ?? \"\"",
            "page.Uri.CleanSegments()[^1] + resourceUrl.Extension()"
          ]
}
```
This spec has three fragments. All of them return a single string, therefore the path will have three elements (`folder1/folder2/file`). The first two navigate back to a gallery page to pick up different elements. The third one gets the last segment of the current page URL and then appends the resource file extension to it.

# Request Retries (`httpRequestRetries`)
HTTP requests will be retried a number of times. By default it is 5 times.

```
"httpRequestRetries": 4
```

# Request Delay (`httpRequestDelayBetweenRetries`) 
In order to avoid IP bans and overloading servers, it is advisable to introduce a delay between HTTP requests. Here you can set a duration in the format **d.hh:mm:ss**. The default delay is 1 second.
```
"httpRequestDelayBetweenRetries": "0.00:30:00"
```

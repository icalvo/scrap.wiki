# Getting started

## Step 1
First of all, upon first installation you must use the `config` verb to set up your system.
```
scrap config
```

This will interactively ask you for some values that are needed:

- `Scrap:Sites`: Path for sites JSON file.
- `Scrap:Database`: Connection string for visited page database.
- `Scrap:BaseRootFolder`: Base download path for the file-based resource repository.
- `Scrap:FileSystemType`: Filesystem type (Local/Dropbox) used by the file-based resource repository and the sites file.

In regards to `Scrap:Database`, you can set the following values:

- A [LiteDB](https://www.litedb.org/) connection string, optionally prepended with the string `[LiteDb]`. A filesystem path is a valid connection string in this case. **This will always be a local filesystem path**, no matter what you choose for `Scrap:FileSystemType`. This is because LiteDB requires a local filesystem.  Examples:
```
/home/ignacio/scrap.db
Filename=/home/ignacio/scrap.db;Connection=shared
[LiteDb]/home/ignacio/scrap.db
[LiteDb]Filename=/home/ignacio/scrap.db;Connection=shared
```

- A [Postgresql](https://postgresql.com/) connection string, prepended with the string `[Postgresql]`. For example:


```
[Postgresql]Host=mydbhost;Port=26257;Database=defaultdb;SSL Mode=VerifyFull;Username=user;Password=password;Include Error Detail=True
```

## Step 2
Then you need to write at least one site in your sites file. Please head to the [[documentation|Scrap-Sites-Configuration]] of this file to know how to do that.

Be aware that this file must be stored in the filesystem you specify in `Scrap:FileSystemType`. So if you specify `Dropbox`, then `Scrap:Sites` is a Dropbox path and you must upload the sites file to that Dropbox path. 

## Step 3
Once you have a site, you can scrap it by its name:
```text
scrap siteName
```

If you have a site with the same name as some of the command line verbs (e.g. `traverse`), you can use the `--name` option:

```text
scrap --name option
```

You can also run a site with a URL. In this case, the [[URL pattern|Scrap-Sites-Configuration#url-pattern-urlpattern]] will be used to match the provided URL with a specific site:
```shell
scrap http://example.com/gallery/3430
```

To run all sites that have defined both a root URL and some resource configuration:
```shell
scrap all
```

# Introduction
`scrap` is a command line with several verbs. The general syntax is:

```shell
scrap VERB [OPTIONS...]
```

The available verbs are:
- The configuration verbs `configure` and `showconfig`
- The version verb `version`
- The modular verbs `traverse`, `resources`, `download` and `markvisited`.
- The default verb `scrap`, which is a combination of the modular verbs. Being the default one, we can omit it (e.g. instead of `scrap scrap ...` you can simply use `scrap ...`)
- `all`, which will execute all automatic sites.
- The visited page management verb `visited` which lets you manage the database of visited pages.

Some verbs (`scrap`, `all`, `traverse`, `resources`, `download`) ask for a [[site|Scrap-Sites-Configuration]] (either by using its name or a root URL that can be matched to one of them by its [[URL pattern|Scrap-Sites-Configuration#url-pattern-urlpattern]]).

Let's take a first look at the modular verbs so that we can understand the `scrap` verb.

**`traverse`** walks through the pages of a full site following the [[adjacency XPath|Scrap-Sites-Configuration#adjacency-specification-adjacencyxpath]]. The output is a **list of page URLs**, one per line.

**`resources`** takes a list of page URLs through the standard input or the `--urls` parameter. For each page URL it analyzes the page using the [[resource XPath|Scrap-Sites-Configuration#resource-specification-resourcexpath]] and outputs all the resource URLs it finds. In order to use it in further steps, it also outputs indexes of the page (as they come) and the resource (as they are found in each page).

```
1 http://example.com/item/12 1 http://example.com/images/12/img3409.jpg
1 http://example.com/item/12 2 http://example.com/images/12/img3445.jpg
1 http://example.com/item/12 3 http://example.com/images/12/img139.jpg
2 http://example.com/item/13 1 http://example.com/images/13/img12300.jpg
2 http://example.com/item/13 2 http://example.com/images/13/img888.jpg
```

**`download`** takes an input like the one generated with `resources` (also through stdin or the `--urls` parameter), and downloads it to the configured resource repository.

**`markasvisited`** takes a page URL and marks it as visited in the page markings database.

Having these modular operations we can understand better what the default verb `scrap` does. We can even rebuild the `scrap` functionality using the modular operations and shell piping:
```powershell
$Env:Scrap_Site__DefaultName = "mysite";
scrap traverse `
| %{
    $_ | scrap resources | scrap download;
    $_ | scrap markvisited
}
```
This script does approximately the same as `scrap`, but much less efficiently. The reason is that `resources` and `download` will request again each page generated by `traverse`.

Being a combination of the other operations, `scrap` accepts all the parameters that the other ones accept, plus other two that allow you to disable the `download` and the `markvisited` step (`--disableresourcewrites` and `--disablemarkingvisited`).

The modular operations can be useful by themselves. You may be interested just in traversing a site and getting the page URLs. You can in fact pipe `traverse` with `download` if you want to download the HTML files of a site.

```powershell
$Env:Scrap_Site__DefaultName = "mysite";
.\scrap traverse `
| %{ "1 $_ 1 $_" } `
| .\scrap download `
| .\scrap markvisited
```

Another example: let's imagine a webcomic that has the usual first/next/prev/last navigation links, but the root URL opens the _first_ page of the comic and not the last (most recent) one; and there is no fixed URL that opens that last page. This prevents you to start from the most recent page and work your way into the past, which is the recommended way in order to do incremental scrap jobs.

One way to solve this problem is to declare two sites: the first one is resource-less and navigates through the "last" navigation links, starting by the root URL. The second one will be the usual site, with resource config, that navigates through the "prev" navigation links, and that does NOT have a root URL:

```json
  {
    "name": "webcomic",
    "urlPattern": "webcomic.com",
    "adjacencyXPath": "XPATH OF THE 'PREV' NAVIGATION LINK",
    "resourceXPath": "IMAGE RESOURCE PATH",
    "resourceRepository": {
      "type": "filesystem",
      "rootFolder": "/downloads/webcomic",
        "pathFragments": [
            "resourceUrl.CleanSegments()[^1]"
        ]
    }
  },
  {
    "name": "webcomicGetLast",
    "rootUrl": "https://webcomic.com/",
    "adjacencyXPath": "XPATH OF THE 'LAST' NAVIGATION LINK"
  }
```

We can then combine both with this script:

```powershell
scrap traverse webcomicGetLast --fullscan `
| Select-Object -Last 1 `
| ForEach-Object { scrap $_ }
```

or, abbreviated:
```powershell
scrap t webcomicGetLast -f | select -l 1 | % { scrap $_ }
```


Notice `--fullscan` (since we must always traverse the main page, therefore we must ignore our visited page database), and also that we can simply use the URL in the latest call thanks to the `urlPattern` that is set in the `webcomic` site.

**`all`** lets you execute all automatic sites. An automatic site must have in itself all that is necessary to execute, that is: a `rootUrl` and a resource configuration (`resourceXPath` and `resourceRepository`).

**`visited`** will let you search by regular expression. The command shows all the visited pages that match the expression.

If you add the `delete` subcommand it will also delete all the matches from the database.

The following example shows and deletes all pages that contain the string "4309":
```powershell
scrap v .*4309.* delete
```

**`configure`** lets you configure the application, either interactively (no parameters), or modifying one configuration key with the `KEY` and `VALUE` values.

**`showconfig`** shows all the configuration keys.

# Reference
Reference of the tool, taken from the help:
```
  scrap                        (Default Verb) Scraps a site

  -f, --fullscan                        Navigate through already visited pages
  -a, --downloadAlways                  Download resources even if they are already downloaded
  -m, --disableMarkingVisited, --dmv    Disable mark as visited
  -r, --disableResourceWrite, --drw     Download resources even if they are already downloaded
  -n, --name                            Site name
  -r, --rooturl                         Root URL
  -v, --verbose                         Verbose output

  SITE_OR_ROOT_URL (pos. 0)             Site name or root URL

  all                          Executes all sites with a root URL and resource configuration

  -f, --fullscan                        Navigate through already visited pages
  -a, --downloadAlways                  Download resources even if they are already downloaded
  -m, --disableMarkingVisited, --dmv    Disable mark as visited
  -w, --disableResourceWrite, --drw     Download resources even if they are already downloaded
  -v, --verbose                         Verbose output

  configure, c, cfg, config    Configures the tool

  -v, --verbose     Verbose output
  KEY (pos. 0)      Config key (e.g. Scrap:BaseRootFolder)
  VALUE (pos. 1)    Value for the key


  deletevisited, dv            Searches and removes visited pages

  -v, --verbose      Verbose output
  SEARCH (pos. 0)

  download, d                  Downloads resources as given by the console input

  --downloadalways               Download resources even if they are already downloaded
  -u, --urls                     Resource URLs to download [PIPELINE]
  -n, --name                     Site name
  -r, --rooturl                  Root URL
  -v, --verbose                  Verbose output
  SITE_OR_ROOT_URL (pos. 0)      Site name or root URL

  resources, r                 Lists all the resources available in pages provided by console input

  -u, --urls                     Page URLs [PIPELINE]
  --onlyResourceLink             Output only the resource link instead of the format expected by 'scrap download'
  -n, --name                     Job definition name
  -r, --rooturl                  Root URL
  -v, --verbose                  Verbose output
  SITE_OR_ROOT_URL (pos. 0)      Site name or root URL

  searchvisited, sv            Searches visited pages

-v, --verbose      Verbose output
  SEARCH (pos. 0)    Regular expression to search

  traverse, t                  Lists all the pages reachable with the adjacency path

  -n, --name                     Job definition name
  -r, --rooturl                  Root URL
  -v, --verbose                  Verbose output
  -f, --fullscan                 Navigate through already visited pages
  SITE_OR_ROOT_URL (pos. 0)      Site name or root URL

  help                         Display more information on a specific command.
  version                      Display version information.
```

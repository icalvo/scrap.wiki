   scrap|s (Default): Executes a job definition from the database
        /all                   : Starts all the job definitions with a root URL set
        /disablemarkingvisited : Disable mark as visited
        /disableresourcewrites : Disable writing the resource
        /downloadalways        : Download resources even if they are already downloaded
        /fullscan              : Navigate through already visited pages
        /name                  : Job definition name (String)
        /rooturl               : URL where the scrapping starts (String)

   traverse|t: Lists all the pages reachable with the adjacency path
        /f /fullscan : Navigate through already visited pages
        /n /name     : Job definition name (String)
        /r /rooturl  : URL where the scrapping starts (String)

   resources|r: Lists all the pages reachable with the adjacency path
        /n /name             : Job definition name (String)
        /o /onlyresourcelink : Output only the resource link instead of the format expected by 'scrap download'
        /p /pipeline         : Pipeline (String[])
        /r /rooturl          : URL where the scrapping starts (String)

   download|d: Lists all the pages reachable with the adjacency path
        /d /downloadalways : Download resources even if they are already downloaded
        /n /name           : Job definition name (String)
        /p /pipeline       : Pipeline (String[])
        /r /rooturl        : URL where the scrapping starts (String)

   markvisited|m: Lists all the pages reachable with the adjacency path
        /n /name     : Job definition name (String)
        /p /pipeline : Pipeline (String[])
        /r /rooturl  : URL where the scrapping starts (String)

   Global Parameters:
        /dbg|debug : Runs a debugger session at the beginning
        /help|h|?  : Help
        /v|verbose : Verbose output
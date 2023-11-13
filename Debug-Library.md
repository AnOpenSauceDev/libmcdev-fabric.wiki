The debug library is the heart of all functionality, and is extensively used within this mod itself.

## Creating a Debug Logger
``` java
    @Override
    public void onInitialize() {
        Debug DebugLogger = new Debug("Example Debug Logger"); // create a logger instance
        DebugLogger.Log("Hello World!"); // print "Hello World", but ONLY if the user is in a development environment.
    }
```

## Executing Developer-Only code
``` java

    Logger NormalLogger = LoggerFactory.getLogger("Logger!");

    @Override
    public void onInitialize() {
        if(Debug.isDev){
              DebugLogger.Log("Hello Developers!"); // despite this logger printing in normal minecraft as well, it will not print, due to the developer check not passing.
        }
    }
```

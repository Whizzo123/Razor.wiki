# Summary
Razor is our core runtime library.

# Classes

## Engine

This class is responsible for setting up our library from initialising our Renderer to registering our Systems.

## Log

The Log class is responsible for managing the logs for our game engine and are split into two groups.

_RZ_CORE..._ is to be used for all log messages within the Razor library.

_RZ_..._ is to be used for all log messages from libraries that are using the Razor library.

## Application

The Application class is responsible for containerising the application using Razor it is defined by the client application using the library and is basically what our entry point will call to start running.
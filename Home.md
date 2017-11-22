Welcome to the pandora-2.0 wiki!

## Docs
* [Plugins creation](https://github.com/NesCafe62/pandora-2.0/wiki/Plugin-creation)

## Goals

* Minimalistic, simple to use and at the same time flexible, secure and reliable (tricky combination, i know)

* Targeted for projects for which ready off-the-box solutions are not suitable

* Opportunity to customize every behavior, any visuals anything you want (without need for altering source code of core and plugin classes, just extending from them)

* Grow infrastructure of high-quality plugins for different application types (from daemon socket services to blogs, forums, and web-stores)

## Current state

* Multiple applications (directory /apps). Each app has own entry point (index.php)

* Plugins
    + Done:
        - MVC-pattern architecture (models and controllers are optional: you can use plugin as utility class with static functions)
        - routing with reference to corresponding controller functions
        - controllers with route functions that passing parameters to views
        - models that can be two types: database connected (which instances are represent a row in database), and simple data holders (for retrieving data from forms)
        - views with passing parameters from outside (not only controllers can call views)
    + Need to implement:
        - plugin dependencies, to install them automatically later when install feature will be implemented

* System debug logger for errors, exceptions and other events
    + Done:
        - console::log(variable) in any place from code and get output
        - Shows errors, warnings, notices, database queries, redirects
        - Saves messages on redirect and prepend them in the current log (handy feature)

* Debug console (debugger core-plugin)
    + Done:
        - Styles and javascript for debugger plugin
    + Need to implement:
        - Filter messages by category
        - Clear messages log button
        - Formatted output and syntax highlight for nested structures
        - Append log messages for results of ajax requests in debugger

* Database functionality  
    + Doone features:
        - Multiple connections
        - Supported MySQL, PostgreSQL, SQLite (still need some testing)
        - Structured queries (nested arrays): 1. Overriding parameters when calling a query: a few base queries will be enough instead of many variations. 2. Automatic placeholders
        - automatic table and constraints creation (in future planned to compare and alter database scheme with specified in models)
    + Features need to implement:
        - emulate delete with join for PostgreSQL (handy option)
        - unions (need testing)
        - inline expressions to any part of structured query (to use nested selects for example)

## Perspectives

* Public community package exchange platform (plugins, widgets and even applications) as made by other developers and also default 

* Developer application with features:
    - Database management tool (like phpmyadmin but more lightweight and with more clean and convenient UI)
    - File tree and code editor
    - Tool to change projects settings (define some constants to later use in code)
    - Language constants editor
    - Plugins control (enable/disable, install/uninstall, update)

## Far future

Full-stack cloud-based IDE: code, design, debug and test projects in singe environment

* Blueprint diagrams as way compose and test database queries (also maybe to organize some high-level business logic. Will no more required to code, if you want to adjust some settings or behaviors)

* Visual page editor with features:
    - Drag-n-drop blocks
    - Altering page HTHL and CSS with applying changes in corresponding PHP views and css/less/sass files
    - Calculating relative colors (hue shift, saturate/desaturate, lighten/darken) with snap to base color variables, to change whole application color scheme in few clicks

* Collaborative editing functionality for code editor


## Architecture


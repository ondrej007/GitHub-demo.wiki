# GitHub demo

Simple PHP web application written primarily for my job interview purposes.
Uses GitHub API, Latte templates and mardix/Paginator.

## Features
* search for desired GitHub user's repositories and show basic info about them
* search history with paging
* delete history records 'older than x hours' function with really simple protection

It speaks to user in czech only.

## Requirements
- requires PHP 5.3.2 with PDO and cURL extensions.

## Installation
- clone or download project
- use 'composer update' in project directory to obtain used libraries
- set proper database connection values in ./engine/init.php
- import SQL data from ./dump.sql

I promise installation will be smoother in another new project :-)

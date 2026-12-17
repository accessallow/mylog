# MyLog

The first sprint of a link-logging web app: CodeIgniter serves categories as JSON and AngularJS renders them.

![PHP](https://img.shields.io/badge/PHP-5.x-777BB4?logo=php&logoColor=white)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-2.2.0-EF4223?logo=codeigniter&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![AngularJS](https://img.shields.io/badge/AngularJS-1.3-E23237?logo=angularjs&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-3-7952B3?logo=bootstrap&logoColor=white)

## Overview

MyLog is an early project from January 2015, built in one day of pair programming with a friend. The idea was to save useful links under categories. This repository holds the first iteration: project setup, the category model and an AngularJS category list. The link-logging idea was later finished as the *Logger* module of [Expenser](https://github.com/accessallow/Expenser).

## What is implemented

- CodeIgniter 2.2 set up with Bootstrap 3 and AngularJS 1.3 templates.
- `category_model` with add, edit, soft-delete (via a `tag` flag) and list operations.
- `Category/get_all_categories`, a JSON endpoint consumed by an AngularJS `CategoryController` that renders the category table.

## Project Structure

```
application/
  controllers/Category.php        page + JSON endpoint
  models/category_model.php
  views/category/                 list_all_categories.php, delete_category.php
  views/template/                 header/footer with Bootstrap + AngularJS
```

## Getting Started

1. Clone into `htdocs/mylog` (base URL `http://localhost/mylog/`).
2. Create a MySQL database `mylog` with a `link_category` table (`id`, `category_name`, `user`, `tag`). No dump is included; `application/controllers/expjson.json` shows sample rows.
3. Adjust `application/config/database.php` if needed and open `http://localhost/mylog/index.php/Category`.

## Author

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)

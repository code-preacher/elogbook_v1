# E-Logbook (Version 1)

A simple online logbook for students on industrial training.

## Features

- Student registration and login
- Fill in and view logbook entries
- Admin login and search

## Built with

- PHP
- MySQL (MySQLi)

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/elogbook_v1.git
   ```
3. Create a MySQL database named `e_logbook` and import `sql/e_logbook.sql` (for example in phpMyAdmin).
4. Set your database host, user and password in `connect.php`.
5. Start Apache and MySQL, then open `http://localhost/elogbook_v1/`.

## Database tables

`Admin`, `logbook`, `reg`

## Notes

- See `elogbook_v2` for the later version with supervisor and HOD roles.

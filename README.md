# Customer Management

An administrative area that allows users to manage their customers.

## Technologies Used

### Front-end

* Next.js
* TypeScript
* Tailwind CSS
* Shadcn/ui
* Forms with React Hook Form and Zod
* React Query

### Back-end

* PHP 8.2
* MySQL database
* JWT authentication

## Features

* [x] Administrator user registration
* [x] Load all customers belonging to the logged-in user on the dashboard
* [x] Add a new customer to the logged-in user's account
* [x] View customer information by ID
* [x] Add addresses to a specific customer
* [x] Delete a customer
* [x] Delete an address belonging to a customer
* [x] Update customer information

## Project Setup

Clone this repository:

```bash
git clone https://github.com/TeuSoares/customer-management.git
```

### Front-end:

Install the dependencies and start the application:

```bash id="k9s7m2"
    cd web
```

```bash id="p3x8q1"
    npm install
```

```bash id="v6n4r5"
    npm run dev
```

If you want to use Docker, simply run:

```bash id="t2w5j8"
    cd web
```

```bash id="m7q1c4"
    docker compose up -d
```

Create the `.env` file in the root of the web project:

```bash id="r8d3y6"
    cp .env.example .env
```

Configure the `NEXT_PUBLIC_API_URL` variable in the `.env` file, specifying where your back-end is running (e.g. `http://localhost:8080`).

Your front-end will be running at:

`http://localhost:3000`

### Back-end Setup:

Install the dependencies:

```bash id="a4n6p9"
    cd server
```

```bash id="c7v2k5"
    composer install
```

Or, if you are using Docker:

```bash id="f3m8q1"
    docker compose run --rm composer install
```

Create the `.env` file and configure the required variables:

```bash id="h5r9t2"
    cp .env.example .env
```

```text id="j1w6s4"
DB_CONNECTION=<connection> // MySQL by default
DB_HOST=<host> // 127.0.0.1 by default, but if you are using Docker, set it to mysql
DB_PORT=<port> // 3306 by default
DB_DATABASE=<database_name>
DB_USERNAME=<username>
DB_PASSWORD=<password>

TOKEN_KEY=<JWT_key> // Can be any key
```

### Starting the Server Without Docker

You can use PHP's built-in server. To do so, run:

```bash id="n3b7x2"
    composer run server
```

This command will start a PHP built-in server on port 8080, serving the project's `public` folder.

If you are using Apache, there are two ways to run the project.

1. In the `NEXT_PUBLIC_API_URL` variable in the front-end `.env` file, specify the location where the project is running.

   Example:

```text id="q8k4m1"
http://localhost/<main_folder>/server/public
```

2. Another option is to add the following `.htaccess` file inside the Apache root folder (e.g. `www`), redirecting requests to the `public` folder inside `server`.

```apache id="s5v9d3"
RewriteEngine On
RewriteCond %{REQUEST_URI} !^/mainFolder/server/public/
RewriteRule ^(.*)$ /mainFolder/server/public/$1 [L]
```

### Starting with Docker

```bash id="u2x6p8"
    docker compose up -d nginx
```

This will start the PHP, MySQL, PHPMyAdmin, and Nginx containers.

The server will be running at:

`http://localhost:8080`

### Database Setup

* Create a new database and run the SQL script located inside the `bootstrap` folder in `server` using MySQL.
* If you are using Docker, PHPMyAdmin will be available at: `http://localhost:8081`
* A faster option is to create your database, configure the connections in the `.env` file, and then run:

```bash
composer run migrate
```

Or, if you are using Docker:

```bash
docker compose run --rm composer run migrate
```

This will migrate all tables to the database.

---
layout: post
title:  "Symfony Console Commands - A Comprehensive Guide"
date:   2026-12-10 10:46:56
categories: PHP
description: Symfony Console Commands - A Comprehensive Guide
keywords: [Andrei Pall, blog, php, symfony, framework]
excerpt: Symfony provides a powerful command-line interface (CLI) that helps developers create, configure, manage, debug, test and maintain applications.
---
Symfony provides a powerful command-line interface (CLI) that helps developers create, configure, manage, debug, test and maintain applications. Through the Symfony Console component, developers can automate repetitive tasks, manage databases, generate code, process background jobs and perform application maintenance directly from the terminal.

This article focuses on **Symfony 8**, although most of the commands are also compatible with previous Symfony versions.

## **1. Symfony CLI vs. Symfony Console**

Symfony provides two main command-line tools.

| Tool              | Description                                                                           |
| ----------------- | ------------------------------------------------------------------------------------- |
| `symfony`         | Symfony CLI for project creation, local development and environment management.       |
| `php bin/console` | Application-specific commands for managing and maintaining a Symfony project.         |
| `symfony console` | An alternative to `php bin/console` that integrates with the Symfony CLI environment. |
| `composer`        | PHP dependency management and package installation.                                   |

Most application-specific commands must be executed from the root directory of the Symfony project.

## **2. Project creation and environment commands**

### **Create a new Symfony project**

```
symfony new my_project --version="8.0.*" --webapp
```

Creates a Symfony 8 web application with commonly used packages, including Twig, Doctrine, Security and Forms.

```
symfony new my_project --version="8.0.*"
```

Creates a minimal Symfony application suitable for developing REST APIs, microservices or lightweight applications.

### **Start the development server**

```
symfony server:start
```

Starts the local Symfony development server.

```
symfony server:start -d
```

Starts the server in the background.

### **Stop the development server**

```
symfony server:stop
```

Stops the running local development server.

### **Check the server status**

```
symfony server:status
```

Displays information about the running development server.

### **Display server logs**

```
symfony server:log
```

Displays application and web server logs in real time.

### **Check system requirements**

```
symfony check:requirements
```

Checks whether the installed PHP version, PHP extensions and system configuration meet Symfony's requirements.

### **Check security vulnerabilities**

```
symfony check:security
```

Checks installed dependencies for known security vulnerabilities.

Alternatively, Composer provides:

```
composer audit
```

## **3. General Symfony Console commands**

### **List all available commands**

```
php bin/console list
```

Displays all registered commands, grouped by namespace.

To display only commands belonging to a specific namespace:

```
php bin/console list doctrine
```

```
php bin/console list debug
```

```
php bin/console list make
```

### **Display command documentation**

```
php bin/console help cache:clear
```

Displays the description, arguments, options and usage instructions for a specific command.

Alternatively:

```
php bin/console cache:clear --help
```

### **Display Symfony application information**

```
php bin/console about
```

Displays information about the application, including:

- Symfony version
- PHP version
- Application environment
- Debug mode
- Kernel configuration
- Cache and log directories
- PHP configuration

### **Common command options**

| Option             | Description                                         |
| ------------------ | --------------------------------------------------- |
| `--help`           | Displays command documentation.                     |
| `--env=prod`       | Executes the command in the production environment. |
| `--env=test`       | Executes the command in the testing environment.    |
| `--no-debug`       | Disables debug mode.                                |
| `--no-interaction` | Disables interactive questions.                     |
| `-n`               | Short version of `--no-interaction`.                |
| `-q`               | Suppresses normal output.                           |
| `-v`               | Enables verbose output.                             |
| `-vv`              | Enables more detailed output.                       |
| `-vvv`             | Enables debug-level output.                         |
| `--version`        | Displays application version information.           |

Example:

```
php bin/console cache:clear --env=prod --no-debug -vvv
```

## **4. Cache management commands**

Symfony uses caching to improve application performance by storing compiled configuration, templates, service definitions and other application data.

### **Clear the application cache**

```
php bin/console cache:clear
```

Clears and, by default, warms up the cache for the current environment.

For production:

```
php bin/console cache:clear --env=prod --no-debug
```

### **Clear cache without warming it up**

```
php bin/console cache:clear --no-warmup
```

Clears the cache without immediately regenerating it.

### **Warm up the cache**

```
php bin/console cache:warmup --env=prod
```

Prepares cached application resources before receiving incoming requests.

This is particularly useful during production deployments.

### **List available cache pools**

```
php bin/console cache:pool:list
```

Displays all registered application cache pools.

### **Clear a specific cache pool**

```
php bin/console cache:pool:clear cache.app
```

Clears cached data from the `cache.app` pool without clearing the entire Symfony application cache.

### **Clear all cache pools**

```
php bin/console cache:pool:clear --all
```

Clears all registered cache pools. This should be used carefully in production.

## **5. Code generation commands (MakerBundle)**

Symfony MakerBundle simplifies development by automatically generating commonly used application components.

Install MakerBundle using Composer:

```
composer require --dev symfony/maker-bundle
```

### **Available code generation commands**

| Command                    | Description                                 |
| -------------------------- | ------------------------------------------- |
| `make:controller`          | Creates a controller.                       |
| `make:entity`              | Creates or modifies a Doctrine entity.      |
| `make:crud`                | Generates CRUD functionality for an entity. |
| `make:form`                | Creates a Symfony form class.               |
| `make:command`             | Creates a custom console command.           |
| `make:user`                | Creates a security user class.              |
| `make:security:form-login` | Generates form-based authentication.        |
| `make:security:custom`     | Creates a custom authenticator.             |
| `make:registration-form`   | Generates a user registration form.         |
| `make:reset-password`      | Generates password reset functionality.     |
| `make:migration`           | Generates a database migration.             |
| `make:validator`           | Creates a custom validation constraint.     |
| `make:subscriber`          | Creates an event subscriber.                |
| `make:message`             | Creates a Messenger message and handler.    |
| `make:twig-extension`      | Creates a Twig extension.                   |
| `make:voter`               | Creates an authorization voter.             |
| `make:fixtures`            | Creates a database fixtures class.          |
| `make:test`                | Generates a test class.                     |

Some commands require additional Symfony packages.

### **Generate a controller**

```
php bin/console make:controller ProductController
```

Generates a controller and, when Twig is installed, an associated Twig template.

Typical generated files:

```
src/Controller/ProductController.php
templates/product/index.html.twig
```

### **Generate an entity**

```
php bin/console make:entity Product
```

Starts an interactive process that allows developers to define database fields, data types, nullable properties and entity relationships.

Typical generated files:

```
src/Entity/Product.php
src/Repository/ProductRepository.php
```

### **Generate CRUD functionality**

```
php bin/console make:crud Product
```

Generates functionality for creating, reading, updating and deleting records.

It typically generates a controller, a form class and Twig templates.

### **Generate a form**

```
php bin/console make:form ProductType Product
```

Creates a Symfony form class associated with the `Product` entity.

```
src/Form/ProductType.php
```

### **Generate a custom command**

```
php bin/console make:command app:process-data
```

Creates a custom console command that can be used for scheduled tasks, data processing and application maintenance.

## **6. Doctrine database commands**

Doctrine ORM allows Symfony applications to interact with relational databases using PHP objects.

Install Doctrine using:

```
composer require symfony/orm-pack
```

### **Create a database**

```
php bin/console doctrine:database:create
```

Creates the database configured in the application's `DATABASE_URL` environment variable.

```
php bin/console doctrine:database:create --if-not-exists
```

Creates the database only if it does not already exist.

### **Delete a database**

```
php bin/console doctrine:database:drop --force
```

Permanently deletes the configured database.

**Warning:** This command deletes the database and its contents. It should not be executed in production unless explicitly required and properly backed up.

### **Validate the database schema**

```
php bin/console doctrine:schema:validate
```

Checks whether Doctrine entity mappings are valid and whether the database schema matches the entity definitions.

### **Display mapped entities**

```
php bin/console doctrine:mapping:info
```

Displays all entities managed by Doctrine.

### **Display SQL required to update the schema**

```
php bin/console doctrine:schema:update --dump-sql
```

Displays the SQL statements required to synchronize the database schema with the entity definitions without executing them.

### **Update the database schema directly**

```
php bin/console doctrine:schema:update --force
```

Directly modifies the database schema.

Database migrations are recommended instead of this command, particularly in production environments.

### **Execute an SQL query**

```
php bin/console dbal:run-sql "SELECT * FROM product"
```

Executes a raw SQL query against the configured database.

For a specific database connection:

```
php bin/console dbal:run-sql --connection=archive01 "SELECT COUNT(*) FROM product"
```

This is useful in applications that manage multiple database connections.

### **Execute a DQL query**

```
php bin/console doctrine:query:dql "SELECT p FROM App\Entity\Product p"
```

Executes a Doctrine Query Language query using entity classes instead of database table names.

## **7. Database migration commands**

Doctrine Migrations provides a structured and version-controlled approach to managing database schema changes.

### **Generate a migration**

```
php bin/console make:migration
```

Compares the entity definitions with the existing database schema and generates a migration containing the required SQL statements.

Alternatively:

```
php bin/console doctrine:migrations:diff
```

### **Execute database migrations**

```
php bin/console doctrine:migrations:migrate
```

Executes all pending migrations.

For automated production deployments:

```
php bin/console doctrine:migrations:migrate --env=prod --no-interaction
```

### **Preview migrations**

```
php bin/console doctrine:migrations:migrate --dry-run
```

Displays the migration operations without applying the database changes.

### **Display migration status**

```
php bin/console doctrine:migrations:status
```

Displays migration information, including executed, available and pending migrations.

### **List all migrations**

```
php bin/console doctrine:migrations:list
```

Displays all known migration versions and their execution status.

### **Generate an empty migration**

```
php bin/console doctrine:migrations:generate
```

Creates an empty migration class that can be populated manually with SQL statements.

### **Roll back a migration**

```
php bin/console doctrine:migrations:migrate prev
```

Migrates the database to the previous migration version.

Rollback is only possible when the migration provides a valid reverse operation. Rolling back may also result in data loss.

### **Recommended database development workflow**

## **8. Database fixtures commands**

Fixtures are used to populate databases with sample or testing data.

Install DoctrineFixturesBundle:

```
composer require --dev orm-fixtures
```

### **Generate a fixtures class**

```
php bin/console make:fixtures ProductFixtures
```

Creates a fixtures class where sample database records can be defined.

### **Load fixtures**

```
php bin/console doctrine:fixtures:load
```

Populates the database using registered fixtures.

**Warning:** By default, this command purges existing database data before loading fixtures.

### **Append fixtures to existing data**

```
php bin/console doctrine:fixtures:load --append
```

Loads fixtures without purging existing database records.

### **Load a specific fixtures group**

```
php bin/console doctrine:fixtures:load --group=ProductFixtures
```

Executes only fixtures belonging to the specified group.

## **9. Debugging commands**

Symfony provides extensive debugging commands that help developers inspect application configuration, routes, services and dependencies.

### **Display all registered routes**

```
php bin/console debug:router
```

Displays route names, HTTP methods, paths and other routing information.

To display associated controllers:

```
php bin/console debug:router --show-controllers
```

To inspect a specific route:

```
php bin/console debug:router app_product_index
```

### **Test whether a URL matches a route**

```
php bin/console router:match /api/products
```

Determines which route matches the specified URL.

For a specific HTTP method:

```
php bin/console router:match /api/products --method=POST
```

This is particularly useful when developing REST APIs.

### **Display registered services**

```
php bin/console debug:container
```

Displays services registered in the Symfony dependency injection container.

To inspect a specific service:

```
php bin/console debug:container App\Service\ProductService
```

To display service arguments:

```
php bin/console debug:container App\Service\ProductService --show-arguments
```

### **Display available autowiring types**

```
php bin/console debug:autowiring
```

Displays classes and interfaces that can be automatically injected into services and controllers.

### **Display registered event listeners**

```
php bin/console debug:event-dispatcher
```

Displays registered event listeners and subscribers.

To inspect a specific event:

```
php bin/console debug:event-dispatcher kernel.request
```

### **Display application configuration**

```
php bin/console debug:config
```

Displays available configuration extensions.

To inspect specific components:

```
php bin/console debug:config framework
php bin/console debug:config security
php bin/console debug:config doctrine
php bin/console debug:config twig
```

### **Display configuration reference**

```
php bin/console config:dump-reference framework
```

Displays the available configuration options and default values for the FrameworkBundle.

### **Display environment variables**

```
php bin/console debug:container --env-vars
```

Displays environment variables referenced by the service container.

```
php bin/console debug:dotenv
```

Displays information about environment variables loaded from `.env` files and their precedence.

These commands may expose sensitive configuration values. Avoid sharing their output publicly.

### **Debug additional Symfony components**

| Command             | Description                                             |
| ------------------- | ------------------------------------------------------- |
| `debug:twig`        | Displays available Twig functions, filters and tests.   |
| `debug:form`        | Displays form types and their configuration options.    |
| `debug:validator`   | Displays validation constraints.                        |
| `debug:translation` | Displays translation messages and missing translations. |
| `debug:serializer`  | Displays serializer metadata for a class.               |
| `debug:firewall`    | Displays security firewall configuration.               |
| `debug:messenger`   | Displays Messenger messages and handlers.               |

## **10. Configuration validation commands**

Linting commands identify configuration and syntax errors before an application is deployed.

### **Validate YAML files**

```
php bin/console lint:yaml config/
```

Checks YAML configuration files for syntax errors.

### **Validate Twig templates**

```
php bin/console lint:twig templates/
```

Checks Twig templates for syntax errors.

### **Validate translation files**

```
php bin/console lint:xliff translations/
```

Checks XLIFF translation files for errors.

### **Validate the service container**

```
php bin/console lint:container
```

Checks service definitions, dependency injection configuration and argument type compatibility.

### **Validate production configuration**

```
php bin/console lint:container --env=prod
```

Validates the service container using production configuration.

These commands are particularly useful in GitLab CI/CD and GitHub Actions pipelines.

## **11. Security commands**

Symfony Security provides authentication, authorization and password management functionality.

### **Generate a user entity**

```
php bin/console make:user
```

Creates a user class that implements Symfony's security interfaces.

### **Generate login functionality**

```
php bin/console make:security:form-login
```

Generates form-based authentication functionality.

### **Generate a custom authenticator**

```
php bin/console make:security:custom
```

Creates a custom authentication class.

This can be useful when implementing API authentication or specialized authentication mechanisms.

### **Hash a password**

```
php bin/console security:hash-password
```

Interactively generates a secure password hash using the application's configured password hasher.

### **Generate an authorization voter**

```
php bin/console make:voter ProductVoter
```

Creates a custom voter used to implement authorization rules, such as determining whether a user is allowed to edit or delete a particular record.

### **Inspect security firewalls**

```
php bin/console debug:firewall
```

Displays the application's registered security firewalls.

```
php bin/console debug:firewall main
```

Displays detailed information about the `main` firewall.

## **12. Secrets management commands**

Symfony provides an encrypted secrets vault for storing sensitive application configuration, such as API keys and database passwords.

### **Generate encryption keys**

```
php bin/console secrets:generate-keys
```

Generates the encryption and decryption keys required by the secrets vault.

For production:

```
php bin/console secrets:generate-keys --env=prod
```

### **Store a secret**

```
php bin/console secrets:set API_KEY --env=prod
```

Prompts the developer to enter a secret value and stores it in encrypted form.

### **List available secrets**

```
php bin/console secrets:list --env=prod
```

Displays the names of registered secrets.

### **Remove a secret**

```
php bin/console secrets:remove API_KEY --env=prod
```

Removes the specified secret from the vault.

### **Decrypt secrets into a local environment file**

```
php bin/console secrets:decrypt-to-local --env=prod
```

Decrypts production secrets into a local environment file.

The generated file contains sensitive information and must not be committed to version control.

## **13. Symfony Messenger commands**

Symfony Messenger allows applications to process messages synchronously or asynchronously using transports such as Redis, RabbitMQ and Doctrine.

Install Messenger:

```
composer require symfony/messenger
```

### **Generate a message and handler**

```
php bin/console make:message ProcessArchive
```

Generates a message class and its associated handler.

### **Configure the message transport**

```
php bin/console messenger:setup-transports
```

Initializes configured transports where supported.

### **Start a message worker**

```
php bin/console messenger:consume async
```

Starts a worker that consumes messages from the `async` transport.

With verbose logging:

```
php bin/console messenger:consume async -vv
```

With execution limits:

```
php bin/console messenger:consume async \
    --time-limit=3600 \
    --memory-limit=128M \
    --limit=100
```

| Option                | Description                                                   |
| --------------------- | ------------------------------------------------------------- |
| `--time-limit=3600`   | Stops the worker after approximately one hour.                |
| `--memory-limit=128M` | Stops the worker when the configured memory limit is reached. |
| `--limit=100`         | Stops the worker after processing 100 messages.               |
| `-vv`                 | Displays detailed processing information.                     |

### **Display queued message statistics**

```
php bin/console messenger:stats
```

Displays the number of queued messages for transports that support message counting.

### **Display failed messages**

```
php bin/console messenger:failed:show
```

Displays messages that could not be processed successfully.

### **Retry failed messages**

```
php bin/console messenger:failed:retry
```

Attempts to process failed messages again.

### **Remove a failed message**

```
php bin/console messenger:failed:remove 10
```

Removes the failed message with ID `10`.

### **Stop running workers**

```
php bin/console messenger:stop-workers
```

Signals workers to stop gracefully after completing their current work.

This command is particularly useful during application deployments.

### **Messenger processing architecture**

\*After configured retries are exhausted, if a failure transport is configured.

## **14. Translation commands**

Symfony Translation provides multilingual application support.

### **Extract translation messages**

```
php bin/console translation:extract nl
```

Identifies translatable messages used in the application.

To write the extracted messages into translation files:

```
php bin/console translation:extract nl --force
```

### **Debug translations**

```
php bin/console debug:translation nl
```

Displays Dutch translation messages, including missing and unused translations.

For a specific translation domain:

```
php bin/console debug:translation nl --domain=messages
```

## **15. Asset management commands**

### **Install bundle assets**

```
php bin/console assets:install public
```

Copies public assets provided by installed bundles into the public directory.

To create symbolic links instead of copying files:

```
php bin/console assets:install public --symlink
```

### **Compile AssetMapper assets**

```
php bin/console asset-map:compile
```

Compiles assets for production when using Symfony AssetMapper.

### **Debug mapped assets**

```
php bin/console debug:asset-map
```

Displays assets managed by AssetMapper.

### **Install JavaScript packages**

```
php bin/console importmap:require bootstrap
```

Adds Bootstrap to the application's import map without requiring npm.

### **Install import map dependencies**

```
php bin/console importmap:install
```

Downloads JavaScript dependencies defined in the import map configuration.

### **Display outdated JavaScript packages**

```
php bin/console importmap:outdated
```

Displays outdated packages managed by the import map.

### **Update JavaScript packages**

```
php bin/console importmap:update
```

Updates packages managed by the import map.

## **16. Testing commands**

Symfony supports unit, integration and functional testing through PHPUnit.

Install the testing packages:

```
composer require --dev symfony/test-pack
```

### **Generate a test class**

```
php bin/console make:test
```

Starts an interactive process for generating a test class.

### **Execute all tests**

```
php bin/phpunit
```

Alternatively, depending on the project's PHPUnit installation:

```
vendor/bin/phpunit
```

### **Execute a specific test file**

```
php bin/phpunit tests/Controller/ProductControllerTest.php
```

### **Execute a specific test method**

```
php bin/phpunit --filter testProductCreation
```

### **Create a testing database**

```
php bin/console doctrine:database:create --env=test
```

### **Execute migrations in the testing environment**

```
php bin/console doctrine:migrations:migrate --env=test --no-interaction
```

### **Load testing fixtures**

```
php bin/console doctrine:fixtures:load --env=test --no-interaction
```

Using a separate testing database prevents automated tests from modifying development or production data.

## **17. Creating custom Symfony commands**

Custom commands allow developers to implement application-specific operations that can be executed directly from the terminal.

Common use cases include data synchronization, database maintenance, report generation, external API integration, file processing and scheduled tasks.

### **Generate a custom command**

```
php bin/console make:command app:sync-data
```

Create or modify the generated command in:

```
src/Command/SyncDataCommand.php
```

### **Example implementation**

```
<?php

namespace App\Command;

use Symfony\Component\Console\Attribute\AsCommand;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Input\InputOption;
use Symfony\Component\Console\Output\OutputInterface;
use Symfony\Component\Console\Style\SymfonyStyle;

#[AsCommand(
    name: 'app:sync-data',
    description: 'Synchronizes application data'
)]
class SyncDataCommand extends Command
{
    protected function configure(): void
    {
        $this->addOption(
            'server',
            null,
            InputOption::VALUE_REQUIRED,
            'The server to synchronize',
            'default'
        );
    }

    protected function execute(
        InputInterface $input,
        OutputInterface $output
    ): int {
        $io = new SymfonyStyle($input, $output);

        $server = $input->getOption('server');

        $io->title('Data synchronization');

        $io->info('Synchronizing server: ' . $server);

        // Implement synchronization logic here.

        $io->success('Synchronization completed successfully.');

        return Command::SUCCESS;
    }
}
```

### **Execute the custom command**

```
php bin/console app:sync-data
```

Execute the command with a custom option:

```
php bin/console app:sync-data --server=archive01
```

Example output:

&#x20;$ php bin/console app:sync-data --server=archive01

Data synchronization

[INFO] Synchronizing server: archive01

[OK] Synchronization completed successfully.

The example provides the command structure. Actual synchronization logic must be implemented separately.

### **Command return codes**

| Return value       | Exit code | Description                         |
| ------------------ | --------- | ----------------------------------- |
| `Command::SUCCESS` | 0         | Command completed successfully.     |
| `Command::FAILURE` | 1         | Command execution failed.           |
| `Command::INVALID` | 2         | Invalid command usage or arguments. |

Return codes are particularly important when executing Symfony commands through Bash scripts, cron jobs or CI/CD pipelines.

## **18. Scheduling Symfony commands with cron**

Custom Symfony commands can be automatically executed using Linux cron jobs.

Open the crontab configuration:

```
crontab -e
```

Execute a synchronization command every five minutes:

```
*/5 * * * * cd /var/www/my_project && /usr/bin/php bin/console app:sync-data --env=prod >> var/log/sync.log 2>&1
```

### **Common cron schedules**

| Expression     | Execution frequency      |
| -------------- | ------------------------ |
| `* * * * *`    | Every minute             |
| `*/5 * * * *`  | Every five minutes       |
| `*/15 * * * *` | Every fifteen minutes    |
| `0 * * * *`    | Every hour               |
| `0 2 * * *`    | Every day at 02:00       |
| `0 2 * * 1`    | Every Monday at 02:00    |
| `0 0 1 * *`    | First day of every month |

Symfony also provides the Scheduler component as an application-level alternative to traditional cron scheduling.

## **19. Production deployment commands**

A typical Symfony production deployment includes dependency installation, configuration validation, database migrations, asset compilation and cache management.

```
composer install \
    --no-dev \
    --optimize-autoloader \
    --no-interaction
```

```
php bin/console lint:container --env=prod
```

```
php bin/console doctrine:migrations:migrate \
    --env=prod \
    --no-interaction
```

```
php bin/console assets:install public --env=prod
```

```
php bin/console asset-map:compile --env=prod
```

```
php bin/console cache:clear --env=prod --no-debug
```

```
php bin/console messenger:stop-workers --env=prod
```

The exact deployment procedure depends on the application's installed components and infrastructure. For example, asset compilation is only required when using AssetMapper, and Messenger worker management is only necessary when asynchronous message processing is enabled.

Database migrations should be reviewed and backed up before production execution.

## **20. Recommended CI/CD validation commands**

For applications using GitLab CI/CD, the following commands can be included in an automated validation pipeline.

```
composer validate --strict

composer audit

php bin/console lint:yaml config/

php bin/console lint:twig templates/

php bin/console lint:container --env=test

php bin/console doctrine:schema:validate --env=test

php bin/phpunit
```

These commands help detect dependency vulnerabilities, invalid configuration, template errors, database mapping inconsistencies and application regressions before deployment.

Database validation requires an appropriately configured testing database.

## **21. Symfony commands cheat sheet**

| Task                            | Command                                       |
| ------------------------------- | --------------------------------------------- |
| Display application information | `php bin/console about`                       |
| List available commands         | `php bin/console list`                        |
| Clear cache                     | `php bin/console cache:clear`                 |
| Clear production cache          | `php bin/console cache:clear --env=prod`      |
| Create controller               | `php bin/console make:controller`             |
| Create entity                   | `php bin/console make:entity`                 |
| Create CRUD                     | `php bin/console make:crud`                   |
| Create form                     | `php bin/console make:form`                   |
| Create custom command           | `php bin/console make:command`                |
| Create database                 | `php bin/console doctrine:database:create`    |
| Generate migration              | `php bin/console make:migration`              |
| Execute migrations              | `php bin/console doctrine:migrations:migrate` |
| Validate database schema        | `php bin/console doctrine:schema:validate`    |
| Load fixtures                   | `php bin/console doctrine:fixtures:load`      |
| List routes                     | `php bin/console debug:router`                |
| Match URL                       | `php bin/console router:match`                |
| List services                   | `php bin/console debug:container`             |
| Inspect configuration           | `php bin/console debug:config`                |
| Inspect autowiring              | `php bin/console debug:autowiring`            |
| Inspect environment variables   | `php bin/console debug:dotenv`                |
| Validate YAML                   | `php bin/console lint:yaml config/`           |
| Validate Twig                   | `php bin/console lint:twig templates/`        |
| Validate service container      | `php bin/console lint:container`              |
| Hash password                   | `php bin/console security:hash-password`      |
| Store secret                    | `php bin/console secrets:set`                 |
| Start message worker            | `php bin/console messenger:consume async`     |
| Stop message workers            | `php bin/console messenger:stop-workers`      |
| Compile assets                  | `php bin/console asset-map:compile`           |
| Execute tests                   | `php bin/phpunit`                             |
| Check vulnerabilities           | `composer audit`                              |

## **22. Best practices**

- Always use database migrations instead of directly modifying production database schemas.
- Specify `--env=prod` when performing production maintenance.
- Use `--no-interaction` when executing commands through automated deployment pipelines.
- Validate configuration and templates before deploying an application.
- Regularly check dependencies for security vulnerabilities.
- Use custom Symfony commands for repetitive application-specific tasks.
- Use Symfony Messenger for resource-intensive background operations.
- Run production workers through a process manager such as Supervisor or systemd.
- Store sensitive configuration using environment variables or Symfony Secrets.
- Use separate databases for development, testing and production.
- Back up databases before executing potentially destructive commands.
- Implement appropriate logging, execution limits and concurrency protection for scheduled commands.

## **23. Official documentation**

| Component       | Documentation                                                                                                         |
| --------------- | --------------------------------------------------------------------------------------------------------------------- |
| Symfony Console | [Console documentation](https://symfony.com/doc/8.0/console.html?utm_source=chatgpt.com)                              |
| Symfony CLI     | [Symfony CLI documentation](https://symfony.com/doc/current/setup/symfony_cli.html?utm_source=chatgpt.com)            |
| MakerBundle     | [MakerBundle documentation](https://symfony.com/bundles/SymfonyMakerBundle/current/index.html?utm_source=chatgpt.com) |
| Doctrine        | [Doctrine ORM documentation](https://symfony.com/doc/8.0/doctrine.html?utm_source=chatgpt.com)                        |
| Security        | [Security documentation](https://symfony.com/doc/8.0/security.html?utm_source=chatgpt.com)                            |
| Messenger       | [Messenger documentation](https://symfony.com/doc/8.0/messenger.html?utm_source=chatgpt.com)                          |
| Scheduler       | [Scheduler documentation](https://symfony.com/doc/8.0/scheduler.html?utm_source=chatgpt.com)                          |
| Cache           | [Cache documentation](https://symfony.com/doc/8.0/cache.html?utm_source=chatgpt.com)                                  |
| Secrets         | [Secrets documentation](https://symfony.com/doc/8.0/configuration/secrets.html?utm_source=chatgpt.com)                |
| AssetMapper     | [AssetMapper documentation](https://symfony.com/doc/8.0/frontend/asset_mapper.html?utm_source=chatgpt.com)            |
| Testing         | [Testing documentation](https://symfony.com/doc/8.0/testing.html?utm_source=chatgpt.com)                              |
| Deployment      | [Deployment documentation](https://symfony.com/doc/8.0/deployment.html?utm_source=chatgpt.com)                        |

## **Conclusion**

Symfony Console is an essential tool for developing and maintaining Symfony applications. It simplifies project creation, code generation, database management, debugging, security configuration, automated testing and production deployments.

Combined with custom commands, Symfony Messenger, Scheduler and CI/CD pipelines, it provides a powerful foundation for building scalable, maintainable and automated enterprise applications.

**Compatibility note:** This article targets Symfony 8.0 and commonly installed bundles. It covers the most useful commands rather than every possible command. Command availability and options depend on installed package versions, and the examples have not been executed against a live Symfony installation. Use `php bin/console list` and `php bin/console help <escape><command></escape>` to verify the commands available in your application.

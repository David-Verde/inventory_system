# Inventory System

A Rails 8 application for tracking equipment, its current assignee and its transfer history. It answers two different questions: who holds an item now, and how did it get there?

## How a transfer works

An item (`Articulo`) belongs to the inventory catalog. The transfer form selects a recipient (`Persona`). [TransferenciasController](app/controllers/transferencias_controller.rb) updates the item and saves a transfer record inside the same database transaction. If validation fails, the form returns an error and the transaction rolls back.

- Manage items, brands, models and people.
- Sign in to manage inventory and record transfers.
- Inspect the [transfer model test](test/models/transferencia_test.rb) for a concrete example of the assignment history.

## Run locally

Install Docker with the Compose plugin. The [Compose service](docker-compose.yml) mounts this checkout at /rails and publishes port 3000. Start in a fresh development checkout with no production data.

```sh
docker compose build
docker compose run --rm web bin/rails db:prepare
docker compose up
```

Open http://localhost:3000. The default development database is SQLite. The image runs bin/dev, which starts the Rails server and Tailwind CSS watcher. The project pins Ruby 3.4.5. For a local account use the registration flow. Keep local credentials private.

## Verification

```sh
docker compose run --rm web bin/rails test
docker compose run --rm web bin/rubocop
```

The [CI workflow](.github/workflows/ci.yml) also runs Brakeman, an import map audit and system tests. With Chrome available in a configured Rails environment, run `bin/rails test:system`. Review [controller tests](test/controllers) and [system tests](test/system) alongside the business rules.

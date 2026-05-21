## General commands
  - Run tests: `MIX_ENV=test mix test`

  ## Database commands
  pcrm uses [Ecto](https://hexdocs.pm/phoenix/ecto.html) for database management.

  - Run migration: `mix ecto.migrate`
  - Rollback migration: `mix ecto.rollback`

  ## Generating a new resource

  Use the pcrm generator instead of the standard Phoenix one:

  `mix pcrm.gen.live Context Schema plural field:type ...`

  Example:
  
  `mix pcrm.gen.live Orgs Org orgs name:string founded_on:date`

  This wraps [`mix phx.gen.live`](https://hexdocs.pm/phoenix/Mix.Tasks.Phx.Gen.Live.html) and automatically applies project conventions (UUID primary
  keys, citext fields, `null: false`, PaperTrail context functions, `dgettext`/`gettext` translations, authenticated tests) and injects the generated
  routes into the authenticated scope in `lib/pcrm_web/router.ex`.
  
  ### Flags

  | Flag | Description |
  |------|-------------|
  | `--no-router-inject` | Skips route injection and prints the standard Phoenix message instead, for manual addition |

  ### After generating

  Run the migration: `mix ecto.migrate`
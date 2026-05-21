# Common tools
  ## General commands
  - Running tests: `MIX_ENV=test mix test`

  ## DB commands
  Since pcrm employs [Phoenix](https://www.phoenixframework.org/) it also employs [Ecto](https://hexdocs.pm/phoenix/ecto.html). It is encouraged to read
  the Ecto docs, however, the most used tools are documented here.
  - Running migration: `mix ecto.migrate`
  - Rollback migration: `mix ecto.rollback`

  ## Generating a New Resource
  
  Use the pcrm generator instead of the standard Phoenix one:

  `mix pcrm.gen.live Context Schema plural field:type ...`
  
  Example:

  `mix pcrm.gen.live Orgs Org orgs name:string founded_on:date`

  This wraps `mix phx.gen.live` and automatically:

  - Applies project conventions:
    - UUID primary keys
    - citext fields
    - `null: false`
    - PaperTrail context functions
    - `dgettext`/`gettext` translations
  authenticated tests)
  - Injects the generated routes into the authenticated scope in `lib/pcrm_web/router.ex`
  
  ### Flags

  | Flag | Description |
  |------|-------------|
  | `--no-router-inject` | Skips automatic route injection and prints the standard Phoenix routes message instead, so you can add them manually |

  Example without injection:

  `mix pcrm.gen.live Orgs Org orgs name:string --no-router-inject`

  ### After generating

  Run the migration:

  `mix ecto.migrate`
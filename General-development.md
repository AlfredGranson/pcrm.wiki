# Common tools
  ## General commands
  - Running tests: `MIX_ENV=test mix test`

  ## DB commands
  Since pcrm employs [Phoenix](https://www.phoenixframework.org/) it also employs [Ecto](https://hexdocs.pm/phoenix/ecto.html). It is encouraged to read
  the Ecto docs, however, the most used tools are documented here.

  # Generating a new resource
  ## LiveView
  1. Generate a new live resource with `mix pcrm.gen.live`.
      > ex: `mix pcrm.gen.live Customers Customer customers family_name:string`

      This wraps `mix phx.gen.live` and automatically handles: UUID primary keys, citext fields, `null: false` constraints, PaperTrail context functions,
   translations in live views, authentication in tests, and injecting routes into the authenticated scope of the router. Please read the [phx.gen.live](https://hexdocs.pm/phoenix/Mix.Tasks.Phx.Gen.Live.html) docs for more information and command structuring.

  2. In the generated migration (`priv/repo/migrations/`), remove `null: false` from any optional (non-required) fields.

  3. In the generated schema, remove non-required fields from the `validate_required` call.
      > ex: `|> validate_required([:family_name])`

  4. Run `mix gettext.extract --merge` inside the container to update `priv/gettext`. Translate any new strings at this point.


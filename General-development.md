# Common tools
  ## General commands
  - Running tests: `MIX_ENV=test mix test`

  ## DB commands
  Since pcrm employs [Phoenix](https://www.phoenixframework.org/) it also employs [Ecto](https://hexdocs.pm/phoenix/ecto.html). It is encouraged to read
  the Ecto docs, however, the most used tools are documented here.

  # Generating a new resource
  ## LiveView
  1. Generate a new live resource with [mix phx.gen.live](https://hexdocs.pm/phoenix/Mix.Tasks.Phx.Gen.Live.html).
      > ex: `mix phx.gen.live Customers Customer customers family_name:string`

      Custom templates in `priv/templates/` automatically handle: UUID primary keys, citext fields, `null: false` constraints, PaperTrail context
  functions, translations in live views, and authentication in tests.

  2. Add the routes printed by the generator to `lib/pcrm_web/router.ex` under the authenticated scope.

  3. In the generated migration (`priv/repo/migrations/`), remove `null: false` from any optional (non-required) fields.

  4. In the generated schema, remove non-required fields from the `validate_required` call.
      > ex: `|> validate_required([:family_name])`

  5. Run `mix gettext.extract --merge` inside the container to update `priv/gettext`. Translate any new strings at this point.

  6. Run `mix ecto.migrate` inside the container.
- What is Bundler?

- Bundler's Purpose and Rationale

- Gemfile
    - source

    - `bundle config`

    - versions

    - `require: false`

    - valid sources:
        - `git`
            - tag
            - branch
            - ref
        - `path`

    - groups:
        - default
        - development
        - assets
        - test
        - testing
        - staging
        - production

    - `ruby` directive
        - version
        - engine
        - engine version
        - patch level

- `bundle install`
    - Options:
        - `--without`
        - `--path`
        - `--local`
        - `--jobs`
        - `--deployment`

- Gemfile.lock

- `bundle pack` & `vendor/cache`

- Updating dependency (`bundle update`)

- `bundle exec`
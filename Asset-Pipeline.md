- What is Asset Pipeline?
  - Framework
  - Concatenates, Minifies - Javascript, CSS
  - Adds pre-processors - CoffeeScript, SaaS, ERB


- What is fingerprinting?
  - Unique filename based on it's contents
  - Cache Busting


- Rails Asset Pipelining
  - Hash of contents in filename
  - `config.assets.digest`
  - `config.assets.compress`


- Asset Organization
  - `app/assets` - Application Owned
  - `lib/assets` - Shared Libraries
  - `vendor/assets` - Third Party Code


- Sprockets middleware
  - `app/assets` vs `public/assets`
  - `config.serve_static_files`
  - Live compilation
    - `config.assets.compile`


- Asset Precompilation
  - ExecJS
  - Manifest files & directives
    - Index files
    - Directives
      - `require`
      - `require_self`
      - `require_tree`
  - Controller specific assets
    - `<%= javascript_include_tag params[:controller] %>`
    - `<%= stylesheet_link_tag params[:controller] %>`
    - `config.assets.precompile`
  - Customize assets path
    - `config.assets.prefix`


- Preprocessing (Extentions)
  - Order is important
  - ERB extension
    - `asset_path`
    - `asset_data_uri`
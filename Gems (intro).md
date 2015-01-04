- [What is a gem?](http://guides.rubygems.org/what-is-a-gem/)
    - Structure of a gem
        - bin/
        - lib/
        - test/ or spec/
        - README
        - Rakefile
        - [gemspec](http://guides.rubygems.org/specification-reference/)

- What is [RubyGems.org?](http://rubygems.org/)

- Searching for gems
    - `gem search [gem name]`
    - supports regex
    - `-d` switch to view additional details

- Installing gems
    - `gem install [gem name]`

- Listing installed gems
    - `gem list [gem name]`

- Uninstalling gems
    - `gem uninstall [gem name]`

- [Introduction to Gemsets](Gemsets)

- Viewing Documentation
    - [RDoc](http://rdoc.sourceforge.net/doc/)
    - In browser  using `gem server`

- Further Reading
    - Auditing a gem's content
        - Fetching a gem
            - `gem fetch [gem name]`
        - Unpacking a gem
            - `gem unpack [gem name]`

    - [Making your own gem](http://guides.rubygems.org/make-your-own-gem/)
    - [Security Practises](http://guides.rubygems.org/security/)
    - [Command Reference](http://guides.rubygems.org/command-reference/)
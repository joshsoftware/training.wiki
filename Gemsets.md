- What is a gemset?

- Types of gemsets
    - default
    - global
    - custom

- Listing gemsets
    - `rvm gemset list` or `rvm gemset list all`

- Creating a gemset
    - `rvm gemset create [gemset name]`

- Creating a project specific gemset
    - In project's root directory, create a file called `touch .rvmrc`
    - Type `echo "rvm [ruby version]@[gemset name]" > .rvmrc`

- Using an existing gemset
    - `rvm gemset use gemset name` or `rvm use 2.1.5@gemset name`

- Copying a gemset
    - `rvm gemset copy default gemset name`

- Deleting a gemset
    - `rvm gemset delete gemset name`

- Ignoring a gemset
    - `rvm use 2.1.5@gemset name --ignore-gemsets` or
    - `echo "export rvm_ignore_gemsets_flag=1" >> ~/.rvmrc`

- Special files
    - `.ruby_version`
    - `.gemrc`
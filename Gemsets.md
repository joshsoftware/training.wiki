- What is a gemset?

- Types of gemsets
 - default
 - global
 - custom

- How do you use it?
 - Listing (`rvm gemset list` or `rvm gemset list all`)
 - Creating general gemset (`rvm gemset create test_project`)
 - Creating project specific gemset (open `vim .rvmrc` and type `rvm ruby_version@gemset`)
 - Using (`rvm gemset use test_project` or `rvm use 2.1.5@test_project`)
 - Copying (`rvm gemset copy default test_project`)
 - Deleting (`rvm gemset delete test_project`)
 - Ignoring (`rvm use 2.1.5@test_project --ignore-gemsets` or `echo "export rvm_ignore_gemsets_flag=1" >> ~/.rvmrc`)

- `.ruby_version`
- `.gemrc`
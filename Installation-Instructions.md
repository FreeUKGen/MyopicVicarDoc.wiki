Install RVM, follow the instructions here: https://rvm.io/

Once you have RVM installed, install Ruby 1.9.3

    $ rvm install 1.9.3

Create a new gemset for the application.

    $ rvm 1.9.3
    $ rvm gemset create mv

Clone the repository.

    $ git clone https://github.com/FreeUKGen/MyopicVicar.git

cd into the app and add a .rvmrc

    $ cd MyopicVicar
    $ echo "rvm use 1.9.3@mv" > .rvmrc
    $ cd .
    Using /home/diego/.rvm/gems/ruby-1.9.3-p194 with gemset mv

Install the application dependencies

    $ bundle install

Ensure that mongod is running; if not, create a "data" directory outside of the MyopicVicar git repo, cd into it and start mongod with:

    $ mongod --dbpath .

Run the migrations:

    $ bundle exec rake db:migrate

Start the app with:

    $ rails s

### Create admin user for MyopicVicar

cd into MyopicVicar git repo

    $ cd MyopicVicar/

Run the rails console

    $ rails c

Create the admin user:

```ruby
AdminUser.create(:email => "admin@example.com", :password => "password", :password_confirmation => "password")
```

### Pull images from Amazon S3

Run `fog` and copy the output to `~/.fog`. Set the `:aws_access_key_id:` and `:aws_secret_access_key:` to its right values and you should be good to go.
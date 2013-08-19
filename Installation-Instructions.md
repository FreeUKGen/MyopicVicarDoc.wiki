Install `chruby` and `ruby-install`, see here for instructions:

* https://github.com/postmodern/chruby#readme
* https://github.com/postmodern/ruby-install#readme

Once you have both installed, install Ruby 2.0.

    $ ruby-install ruby 2.0.0

Clone the repository.

    $ git clone https://github.com/FreeUKGen/MyopicVicar.git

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

    AdminUser.create(:email => "admin@example.com", :password => "password", :password_confirmation => "password")

### Pull images from Amazon S3

Run `fog` and copy the output to `~/.fog`. Set the `:aws_access_key_id:` and `:aws_secret_access_key:` to its right values and you should be good to go.
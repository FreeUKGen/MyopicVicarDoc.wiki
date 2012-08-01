1. install rvm (rvm.io)
2. install ruby 1.9.3 (rvm install 1.9.3)
3. create a new gemset for 1.9.3@mv: (rvm 1.9.3; rvm gemset create mv)
4. git clone https://github.com/FreeUKGen/MyopicVicar.git
5. Add "rvm use 1.9.3@mv" to .rvmrc and place it inside of the MyopicVicar git repository.
6. cd into the MyopicVicar dir and run bundle install
7. Ensure that mongod is running, if not, create a "data" directory outside of the MyopicVicar git repo, cd into it and run "mongod --dbpath ."
8. run "rake db:migrate"
9. run rails server

Create admin user for MV:

1. cd into MyopicVicar git repo
2. rails c
3. AdminUser.create(:email => "admin@example.com", :password => "password", :password_confirmation => "password")

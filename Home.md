pas vraiment un wiki, juste une prise de note chaotique

git clone
https://www.digitalocean.com/community/tutorials/how-to-use-postgresql-with-your-ruby-on-rails-application-on-ubuntu-14-04


bundle install
installer postgreSQL
sudo apt-get install postgresql postgresql-contrib libpq-dev
database user
sudo -u postgres createuser -s pguser

enlever ?
  pool: 5
  timeout: 5000
  port: 5433

heroku keys:add

heroku run rake db:setup
heroku run rake db:migrate
heroku run rake db:seed


faire un rake tmp:cache:clear quand les assets ne fonctionnent pas

ssh into contradb.com as the non-root user, and get ready for changes:

    contradb-backup
    cd contra
    sudo service nginx stop
    sudo service unicorn_contra stop
    git pull
    bundle install --deployment --without development test
    bundle exec rake assets:precompile

Take a deep breath and migrate the DB

    bin/rake db:migrate

Finally, smack around the webservers so that they'll load new versions:

    sudo service nginx start
    sudo service unicorn_contra start

That's it! You've installed the latest version off of github.

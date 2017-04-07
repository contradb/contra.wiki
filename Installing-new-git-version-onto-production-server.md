ssh into contradb.com as the non-root user, and get ready for changes:

    contradb-backup
    cd contra
    sudo service nginx stop
    sudo service unicorn stop
    git pull
    bundle install --deployment --without development test
    bundle exec rake assets:precompile

Then, if the precompile mentioned creating a new .css file:

    cp public/assets/application-LONG_FINGERPRINT.css public/stylesheets/application.css

And likewise if the precompile created a new .js file:


    cp public/assets/application-LONG_FINGERPRINT.js public/javascripts/application.js


__Be careful!__ Substitute the corresponding new fingerprint for the LONG_FINGERPRINT bits. 

Take a deep breath and migrate the DB

    bin/rake db:migrate

Finally, smack around the webservers so that they'll load new versions:

    sudo service nginx start
    sudo service unicorn start

That's it! You've installed the latest version off of github.

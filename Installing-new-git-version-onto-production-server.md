ssh rails 'at' contradb 'dot' com

    cd contra
    git pull
    . ../source-this
    rake assets:precompile

(Dude, what about DB migrations or gem file updates?)

Then, if the precompile mentioned creating a new .css file:

    cp public/assets/application-LONG_FINGERPRINT.css public/stylesheets/application.css

And likewise if the precompile created a new .js file:


    cp public/assets/application-LONG_FINGERPRINT.js public/javascripts/application.js


__Be careful!__ Substitute the corresponding new fingerprint for the LONG_FINGERPRINT bits. 

Finally, smack around the webservers so that they'll load new versions:

    sudo service nginx restart
    sudo service unicorn restart

That's it! You've installed the latest version off of github. 
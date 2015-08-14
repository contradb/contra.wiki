ssh rails@contradb.com

    cd contra
    git pull
    . ../source-this
    rake assets:precompile

Then, if the precompile mentioned creating a new .css file:

    cp public/assets/application-__LONG_FINGERPRINT__.css public/stylesheets/application.css

And likewise if the precompile created a new .js file:


    cp public/assets/application-__LONG_FINGERPRINT__.js public/javascripts/application.js


Be __careful!__ Substitute the corresponding new fingerprint for the __LONG_FINGERPRINT__ bits. 

Finally, smack around the webservers so that they'll load new versions:

    service nginx restart
    sudo service unicorn restart
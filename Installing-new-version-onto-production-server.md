ssh rails@contradb.com
    cd contra
    git pull
    . ../source-this
    rake assets:precompile
Then, if the precompile mentioned creating a new .css file:
    cp public/assets/application-__REALLYLONGFINGERPRINTHERE__.css public/stylesheets/application.css
And likewise if the precompile created a new .js file:
   cp public/assets/application-__f607973ceb916debb75a8baf6a88dfe6ef5d86231b638554f186800bd9d8f998__.js public/javascripts/application.js
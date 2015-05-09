1. Install binstar: `conda install binstar`
2. Generate an API key: `binstar auth -n TOKEN_NAME -o ORGANIZATION --max-age 22896000 -c --scopes api`
3. Install travis gem: `gem install travis`
4. Encrypt key and add it to .travis.yml: `travis encrypt BINSTAR_TOKEN=BINSTAR_TOKEN --add`
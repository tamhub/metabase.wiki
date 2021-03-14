If you are running a new instance in Herkou, deploy it normally by clicking on the Deploy to Heroku button in this link:

https://www.metabase.com/docs/latest/operations-guide/running-metabase-on-heroku.html

You need to build your own jar file by running `./build/bin` then you need to upload the jar file generated in this path `target/uberjar/metabase.jar` to any accessible server that we can call it later.

Go to this repo https://github.com/tamhub/metabase-buildpack and update `METABASE_URL` in the file `bin/compile` with the url of the jar file.

After finishing deployment of the fresh the Metabase  go to Settings > Buildpacks section remove the Metabase buildback and add the git link of our buildpack `https://github.com/tamhub/metabase-buildpack.git` then Go to Deploy tab and link it with our github repo then select the branch you want to deploy from. then deploy!
 
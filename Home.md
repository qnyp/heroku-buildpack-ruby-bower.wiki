# Home

## Usage

Set `BUILDPACK_URL` for your Heroku app (`#run-bower` means `run-bower` branch).

```shell
$ heroku config:set \
  BUILDPACK_URL='git://github.com/qnyp/heroku-buildpack-ruby-bower.git#run-bower'
```

And push to deployment.

```shell
$ git push heroku master
(snip)
-----> Fetching custom git buildpack... done
-----> Ruby/Rails app detected
(snip)
       Your bundle is complete! It was installed into ./vendor/bundle
       Cleaning up the bundler cache.
       npm http GET http://heroku-buildpack-ruby-bower.s3.amazonaws.com/bower-0.9.2.tgz
(snip)
       bower fetching jquery
(snip)
```

This buildpack installs node and bower after bundling gems.
Then installs JavaScript packages by `bower install`.

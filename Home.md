## heroku-buildpack-ruby-bower

### Usage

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
-----> Using bower version: 0.9.2
-----> Installing JavaScript dependencies using bower 0.9.2
       bower cloning git://github.com/components/jquery.git
       bower caching git://github.com/components/jquery.git
(snip)
```

This buildpack installs node and bower after bundling gems.
Then installs JavaScript packages by running `bower install`.

### Histroy

#### 2013-07-08 (b09f13c)
* Update to bower 0.10.0. (juno)

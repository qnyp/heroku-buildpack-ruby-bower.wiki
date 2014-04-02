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
-----> Using bower version: 1.0.0
-----> Installing JavaScript dependencies using bower 1.0.0
       bower jquery#1.9.1          not-cached git://github.com/components/jquery.git#1.9.1
       bower jquery#1.9.1             resolve git://github.com/components/jquery.git#1.9.1
 (snip)
```

This buildpack installs node and bower after bundling gems.
Then installs JavaScript packages by running `bower install`.

### Histroy

#### 2014-04-02
* Updated heroku-buildpack-ruby (upstream) to [v112](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v112-3272014). (juno)

#### 2014-03-27
* Updated heroku-buildpack-ruby to v111. (juno)
* Updated bower to v1.3.1. (juno)

#### 2014-02-05
* Updated heroku-buildpack-ruby to v100. (juno)

#### 2013-12-10

* Updated bower to 1.2.8. (juno)
* [#15](https://github.com/qnyp/heroku-buildpack-ruby-bower/pull/15) Updated heroku-buildpack-ruby to v84. (aitherios)
* [#16](https://github.com/qnyp/heroku-buildpack-ruby-bower/pull/16) Updated nodejs binary to v0.10.21 (aitherios)
* [#18](https://github.com/qnyp/heroku-buildpack-ruby-bower/pull/18) Removed repetitive bower version message on deploy. (aitherios)

#### 2013-10-24
* [#14](https://github.com/qnyp/heroku-buildpack-ruby-bower/pull/14) Update bower to 1.2.7. (juno)

#### 2013-09-18
* [#13](https://github.com/qnyp/heroku-buildpack-ruby-bower/pull/13) Caching bower packages and registry. (hanachin)

#### 2013-09-04
* [#10](https://github.com/qnyp/heroku-buildpack-ruby-bower/pull/10) Update buildpack to v79 and bower to 1.2.6. (juno)

#### 2013-08-21
* [#9](https://github.com/qnyp/heroku-buildpack-ruby-bower/pull/9) Update to bower 1.2.2. (juno)

#### 2013-08-11
* [#8](https://github.com/qnyp/heroku-buildpack-ruby-bower/pull/8) Update to bower 1.1.2. (juno)

#### 2013-07-23
* [#7](https://github.com/qnyp/heroku-buildpack-ruby-bower/pull/7) Update to bower 1.0.0. (juno)
   * Change from `component.json` to `bower.json`
   * `bower.json` requires `name` option

#### 2013-07-08 (b09f13c)
* [#6](https://github.com/qnyp/heroku-buildpack-ruby-bower/pull/6) Update to bower 0.10.0. (juno)
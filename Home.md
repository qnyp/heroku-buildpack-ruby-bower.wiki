## heroku-buildpack-ruby-bower

### NOTICE
**THIS BUILDPACK IS DEPRECATED**

You can setting up multi-buildpack to use npm packages with default `heroku-buildpack-ruby` buildpack.

See also:
- [Using Multiple Buildpacks for an App | Heroku Dev Center](https://devcenter.heroku.com/articles/using-multiple-buildpacks-for-an-app)
- [Heroku Node.js Support | Heroku Dev Center](https://devcenter.heroku.com/articles/nodejs-support)

----

### Usage

Set `BUILDPACK_URL` for your Heroku app (`#run-bower` means `run-bower` branch).

```console
$ heroku config:set \
  BUILDPACK_URL='git://github.com/qnyp/heroku-buildpack-ruby-bower.git#run-bower'
```

And push to deployment.

```console
$ git push heroku master
(snip)
-----> Fetching custom git buildpack... done
-----> Ruby/Rails app detected
(snip)
-----> Using bower version: 1.7.7
-----> Installing JavaScript dependencies using bower 1.7.7
       bower jquery#1.9.1          not-cached git://github.com/components/jquery.git#1.9.1
 (snip)
```

This buildpack installs node and bower after bundling gems.
Then installs JavaScript packages by running `bower install`.

### Specify Bower version

You can specify bower version to install via `BOWER_VERSION` config var.

```console
$ heroku config:set BOWER_VERSION=1.3.3
```

The versions you can specify:

* `0.9.2` to `1.7.7`(1.7.7 is default)
* `1.3.1-patched` - Patched 1.3.1 to resolve https://github.com/bower/bower/issues/933. Source tree is https://github.com/qnyp/bower/tree/v1.3.1-patched-for-issue-933
* `1.2.8-patched` - Patched 1.2.8 to resolve https://github.com/bower/bower/issues/933. Source tree is https://github.com/neoziro/bower/tree/v1.2.8-patched

Full listing: http://heroku-buildpack-ruby-bower.s3-website-us-east-1.amazonaws.com/

### Histroy

#### 2017-03-03
* Updated heroku-buildpack-ruby (upstream) to [v154](https://github.com/heroku/heroku-buildpack-ruby/blob/v154/CHANGELOG.md#v154-03012017). (juno)

#### 2017-01-19
* Updated heroku-buildpack-ruby (upstream) to [v153](https://github.com/heroku/heroku-buildpack-ruby/blob/v153/CHANGELOG.md#v153-01182016). (juno)

#### 2017-01-17
* Updated heroku-buildpack-ruby (upstream) to [v151](https://github.com/heroku/heroku-buildpack-ruby/blob/v151/CHANGELOG.md#v151-01162016). (juno)

#### 2016-12-24
* Updated heroku-buildpack-ruby (upstream) to [v150](https://github.com/heroku/heroku-buildpack-ruby/blob/v150/CHANGELOG.md#v150-12232016). (juno)

#### 2016-12-02
* Updated heroku-buildpack-ruby (upstream) to [v149](https://github.com/heroku/heroku-buildpack-ruby/blob/v149/CHANGELOG.md#v149-12012016). (juno)

#### 2016-11-18
* Updated heroku-buildpack-ruby (upstream) to [v148](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v148-11172016). (juno)

#### 2016-11-16
* Updated heroku-buildpack-ruby (upstream) to [v147](https://github.com/heroku/heroku-buildpack-ruby/blob/v147/CHANGELOG.md#v147-11152016). (juno)

#### 2016-03-24
* Updated heroku-buildpack-ruby (upstream) to [v146](https://github.com/qnyp/heroku-buildpack-ruby-bower/blob/run-bower/CHANGELOG.md#v146-03232016). (juno)

#### 2016-03-09
* Updated heroku-buildpack-ruby (upstream) to [v145](https://github.com/qnyp/heroku-buildpack-ruby-bower/blob/run-bower/CHANGELOG.md#v145-03082016). (juno)

#### 2016-02-05
* Updated bower to [v1.7.7](https://github.com/bower/bower/blob/master/CHANGELOG.md#177---2015-01-27). (juno)

#### 2016-02-02
* Updated heroku-buildpack-ruby (upstream) to [v144](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v144-02012016). (juno)

#### 2016-01-29
* Updated heroku-buildpack-ruby (upstream) to [v143](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v143-01282016). (juno)

#### 2016-01-28
* Updated bower to [v1.7.6](https://github.com/bower/bower/blob/master/CHANGELOG.md#176---2015-01-27). (juno)

#### 2016-01-23
* Reverted bower v1.7.4. (juno) https://github.com/qnyp/heroku-buildpack-ruby-bower/commit/d2a486428b82874d0555dcd7251055b2d1b7e301#commitcomment-15619931

#### 2016-01-22
* Updated bower to v1.7.4. (juno)

#### 2016-01-16
* Updated heroku-buildpack-ruby (upstream) to [v142](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v142-01142016). (juno)

#### 2015-12-14
* Updated bower to [v1.7.2](https://github.com/bower/bower/releases/tag/v1.7.2). (juno)

#### 2015-12-13
* Updated bower to [v1.7.1](https://github.com/bower/bower/releases/tag/v1.7.1). (juno)

#### 2015-12-09
* Updated bower to [v1.7.0](https://github.com/bower/bower/releases/tag/v1.7.0). (juno)

#### 2015-11-28
* Updated bower to [v1.6.8](https://github.com/bower/bower/releases/tag/v1.6.8). (juno)

#### 2015-11-26
* Updated bower to v1.6.6. (juno)

#### 2015-11-04
* Updated heroku-buildpack-ruby (upstream) to [v141](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v141-11032015). (juno)

#### 2015-10-26
* Updated bower to v1.6.5. (juno)

#### 2015-10-24
* Updated bower to v1.6.4. (juno)

#### 2015-10-17
* Updated bower to v1.6.3. (juno)

#### 2015-10-16
* Updated bower to v1.6.2. (juno)

#### 2015-09-10
* Updated heroku-buildpack-ruby (upstream) to [v140](https://github.com/qnyp/heroku-buildpack-ruby-bower/blob/run-bower/CHANGELOG.md#v140-992015). (juno)

#### 2015-09-01
* Updated heroku-buildpack-ruby (upstream) to [v139](https://github.com/qnyp/heroku-buildpack-ruby-bower/blob/run-bower/CHANGELOG.md#v139-8312015). (juno)

#### 2015-08-24
* Updated bower to v1.5.1. (juno)
* Updated heroku-buildpack-ruby (upstream) to latest master. (juno)

#### 2015-05-20
* Updated heroku-buildpack-ruby (upstream) to [v138](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v138-5192015). (juno)

#### 2015-05-13
* Updated heroku-buildpack-ruby (upstream) to [v137](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v137-5112015). (juno)

#### 2015-05-06
* Updated heroku-buildpack-ruby (upstream) to [v136](https://github.com/qnyp/heroku-buildpack-ruby-bower/blob/run-bower/CHANGELOG.md#v136-562015). (juno)

#### 2015-05-05
* Updated heroku-buildpack-ruby (upstream) to [v135](https://github.com/qnyp/heroku-buildpack-ruby-bower/blob/run-bower/CHANGELOG.md#v135-552015). (juno)

#### 2015-03-04
* Updated heroku-buildpack-ruby (upstream) to [v134](https://github.com/qnyp/heroku-buildpack-ruby-bower/blob/run-bower/CHANGELOG.md#v134-312015). (juno)

#### 2015-01-23
* Updated heroku-buildpack-ruby (upstream) to [v133](https://github.com/qnyp/heroku-buildpack-ruby-bower/blob/run-bower/CHANGELOG.md#v133-1222015). (juno)

#### 2015-01-16
* Updated heroku-buildpack-ruby (upstream) to [v130](https://github.com/qnyp/heroku-buildpack-ruby-bower/blob/run-bower/CHANGELOG.md#v130-1152015). (juno)

#### 2014-10-23
* Updated bower to v1.3.12. (juno)
* Updated heroku-buildpack-ruby (upstream) to [v127](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v126-842014). (juno)

#### 2014-08-08
* Updated bower to v1.3.9. (juno)
* Updated heroku-buildpack-ruby (upstream) to [v126](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v126-842014). (juno)

#### 2014-07-26
* Updated heroku-buildpack-ruby (upstream) to [v123](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v123-7252014). (juno)

#### 2014-07-03
* Updated bower to v1.3.6. (juno)
* Updated heroku-buildpack-ruby (upstream) to [v121](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v121-6302014). (juno)

#### 2014-05-09
* Updated bower to [v1.3.3](https://github.com/bower/bower/releases/tag/v1.3.3). (juno)
* Updated heroku-buildpack-ruby (upstream) to [v118](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v118-562014). (juno)

#### 2014-04-15
* Updated heroku-buildpack-ruby (upstream) to [v117](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v117-4142014). (juno)

#### 2014-04-11
* Updated heroku-buildpack-ruby (upstream) to [v116](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v116-4102014). (juno)

#### 2014-04-08
* [#23](https://github.com/qnyp/heroku-buildpack-ruby-bower/pull/23) Updated bower to v1.3.2. (juno)

#### 2014-04-02
* Updated heroku-buildpack-ruby (upstream) to [v112](https://github.com/heroku/heroku-buildpack-ruby/blob/master/CHANGELOG.md#v112-3272014). (juno)
* [#22](https://github.com/qnyp/heroku-buildpack-ruby-bower/pull/22) Added support to specify bower version. (juno)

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
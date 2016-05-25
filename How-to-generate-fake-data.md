
Have a list of dates in `./tmp/dates.txt`, the format:

```
1891-09-30
1891-10-01
1891-10-02
1891-10-03
1891-10-05
1891-10-06
1891-10-07
1891-10-08
```

Then:

```
$ rm ./db/development.sqlite3
$ bundle exec rake db:migrate
$ rm -rf ./tmp/sdr1/obj/fake
$ mkdir tmp/sdr1/obj/fake
$ bundle exec rake 'fishrappr:populate_fake_data[./tmp/dates.txt]'
$ bundle exec rake fishrappr:reindex_issues
```

(Indexing is driven by the **Issue** now: issues are themselves not yet persisted in Solr, but this allows the Page to be indexed with their next/previous context.)
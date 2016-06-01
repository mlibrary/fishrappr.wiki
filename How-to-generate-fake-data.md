You have:

- a list of barcodes and date ranges in a text file (e.g. `dates.txt`), e.g.

  ```
39015071730662	1890 Sep 29 - 1901 Jun 05
39015071730779	1890 Sep 29 - 1901 Jun 05
39015071730704	1891 Sep 30 - 1892 Jun 04
39015071730647	1892 Oct 01 - 1893 Jun 08
39015071730621	1893 Sep 30 - 1894 Jun 04
```

- for each barcode, a directory in `tmp/sdr1/obj/fake`, e.g. `tmp/sdr1/obj/fake/39015071730662`
- in each barcode folder, a series of text files, in the format `TXT00000000.txt`; these are installed in `tmp/sdr1/obj/fake/$barcode`

Then:

- `$ rm ./db/development.sqlite3; bundle exec rake db:migrate`

  Optional.

- `$ bundle exec rake 'fishrappr:populate_fake_data[./tmp/dates.txt]'`

  Delete all content related to the `fake` namespace from your database, which cascades to solr.

  Then for each barcode, parses the date ranges into possible issues (e.g. the day has to be M-F) and evenly divides the files in the barcode directory to the issues.

  Then creates `Issue` and `Page` objects for the fake issues.

- `$ bundle exec rake fishrappr:reindex_issues[fake]`

  Index the issues in the `fake` namespace.

  You can reindex a specific barcode by passing along the barcode to the rake task: `fishrappr:reindex_issues[fake,39015071730662]`.



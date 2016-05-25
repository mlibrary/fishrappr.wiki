# Installing Issue Data

Issue data should be installed in `tmp/sdr1/obj/mdp`, e.g. the OCR for barcode `mdp.39015071754159` should be installed in `tmp/sdr1/obj/mdp/39015071754159`.

# Rake Task to import daily xml via active record

Closes issue #29

* daily_xml_to_db v1
* updating xml import
* remove issue_no from pages create call

Gets xml files from directory tmp/xml_data; so create this directory if it is not there, then place *.xml files there before running the rake task.

To use: _bundle exec rake data:daily_xml_to_db --trace_

NOTE: The txt files should be stored in tmp/txt_files folder

Lots of output for now; to reduce to one line of output per file alter lib/task/data/daily_xml_to_db.rake L7, change "testing" to something else, like "not_testing".

The rake task itself is in lib/task/data/daily_xml_to_db.rake, it calls the class DailyXmlToDb.new("testing").
The class DailyXmlToDb is defined in service/daily_xml_to_db.rb.
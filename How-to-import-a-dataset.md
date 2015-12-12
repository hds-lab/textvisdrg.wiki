Basic importing
----------------------

```
cd msgvis
python manage.py import_corpus <dataset_file> 
```

For example:
```
python manage.py import_corpus ../datasets/flu_influenza.json
```

After running it, you should be able to use
```
fab runserver
```
to see the basic interface

For the first time user, please run
```
fab load_test_data
```
and
```
fab load_fixtures
```

before fab runserver and log in with admin/admin



Enable keyword functions
-----------------------------

### Run twitter parser

Please make sure you have Java installed on your machine.
```
sudo apt-get install default-jre
```
(The password for the vagrant root is "vagrant")

Please download the [Twitter tokenizer and POS tagger](https://ark-tweet-nlp.googlecode.com/files/ark-tweet-nlp-0.3.2.tgz) and untar it to some where (e.g. ~/textvisdrg/datasets/). 

Then run
```
python manage.py run_tweet_parser <dataset_id> <output_folder> -p <full_path_of_twitter_parser>
```

For example, assuming the dataset id to be 1, and the full twitter parser directory path to be /home/vagrant/textvisdrg/datasets/ark-tweet-nlp-0.3.2. Then the command should be

```
python manage.py run_tweet_parser 1 ../datasets/influenza -p /home/vagrant/textvisdrg/datasets/ark-tweet-nlp-0.3.2
```

This will dump messages into a series of .json files in ../datasets/influenza folder, and then it will automatically create two folders, parsed_tweets and converted_tweets, under that 

### Import twitter parser results

After the previous step finishes, import the results by the following command:
```
python manage.py build_tweet_dictionary <dataset_id> <output_files_with_id_from_the_previous_step>
```

For example, the corresponding command of the setup above should be
```
python manage.py build_tweet_dictionary 1 ../datasets/influenza/converted_tweets/*.id
```

### Do pre-calculation
```
python manage.py precalc_categorical_distribution <dataset_id>
```
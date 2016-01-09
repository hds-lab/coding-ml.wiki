Basic importing
----------------------

Get the dataset file into a folder, and then run importing commands.
(Usually we put dataset files under "datasets" folder.)

```
cd msgvis
python manage.py import_corpus <dataset_file> 
```

For example:
```
python manage.py import_corpus ../datasets/rumor_label.csv
```

Process the dataset
--------------------------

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
python manage.py run_tweet_parser 1 ../datasets/rumor -p /home/vagrant/textvisdrg/datasets/ark-tweet-nlp-0.3.2
```

This will dump messages into a series of .json files in ../datasets/rumor folder, and then it will automatically create two folders, parsed_tweets and converted_tweets, under that 

### Import twitter parser results

After the previous step finishes, import the results by the following command:
```
python manage.py build_tweet_dictionary <dataset_id> <output_files_with_id_from_the_previous_step>
```

For example, the corresponding command of the setup above should be
```
python manage.py build_tweet_dictionary 1 ../datasets/rumor/converted_tweets/*.id
```

Then extract topics (This is for getting the features)
```
python manage.py extract_topics <dataset_id> 
```

For example:
```
python manage.py extract_topics 1
```
(You can chance # topics by adding --topics <topic N>)


After finish all the steps above, you should be able to run
```
fab runserver
```

Then go to http://localhost:8080/textcoder/ to see the main interface.

MacOS Setup Gotchas
----------------------
Below are the steps to get the dataset imported from a Mac machine. You may or may not need to use these steps for Windows. For importing the dataset, the commands need to be run from the Vagrant VM.

Open a terminal at the root of the repository
Start the VM. Use one of the following commands depending on the state of the VM.
```
vagrant up
```
```
vagrant resume
```
From the terminal, connect to the shell
```
vagrant ssh
```
Run the commands from the dataset import instructions listed above, up until running the service.
Before calling "fab runserver" and after running all the data import/process commands, set the dev setting in .env file at lines 3-4: 
```
DJANGO_SETTINGS_MODULE=msgvis.settings.dev
DEBUG=True
```
Then run the server.
```
fab runserver
```
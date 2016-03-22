### How to build

Checkout khoaipx branch first

```bash
git checkout khoaipx
git pull
```

Compile

```bash
ant
```

### Data needed
The input content is stored here

/var/ra/data/data_mining/sites/eva.vn/current/output/content.with.categories.seg.syl.gz

The stopwords can be achieved by

zcat /var/ra/data/data_mining/sites/eva.vn/current/output/content.word.tf.seg.syl.gz | awk '{print $1;}' | head -n 500 > stopwords.txt 

build the vector file by

./bin/recsys/develop.sh recsys.examples.LDAToVector SavedLDAModelFile StopwordsFile InputFile OutputFile

SavedLDAModelFile: the model saved by LDA
StopwordsFile: the stopwords file that we built before
InputFile: the input content
OutputFile: the output vector

The file included URLs users read - website user file:

/var/ra/data/recsys/webdata/sites/eva.vn/user_history/current/output/website.user.gz
/var/ra/data/crawler/sites/eva.vn/full/current/output/parsed_pages.gz

parse it to get URLFile:

bin/recsys/develop.sh recsys.examples.UserHistoryParser2 WebsiteUserFile KeywordsFile ParsedPageFile outputFile

### Run daemon

Run the service by

```bash
bin/recsys/develop.sh -Xmx4G recsys.Daemon usersim --input=InputFile --url=URLFile --vector=vectorFile --loadmodel=modelFile --stopwords=stopwordsFile --topics=numberTopics --segmented=true  
```

input option: the location of input content file
url option: the location of file included URLs users read
vector option: the location of vector file
loadmodel option: load the model from saved file.
stopwords option: location of stopwords file (cannot be null)
numtopics option: number of topics that you produced using LDA
segmented option: vni or syllable (true: Vni, false: Syl)
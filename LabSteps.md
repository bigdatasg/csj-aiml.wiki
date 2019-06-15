Helpful Tips and Heads up:
1. Ignore Warnings that are displayed.
    Sometimes many warnings are printed on the cloud shell regarding many technical aspects of various cloud components.
    These do not affect the progress in the lab. 
2. Look out for and pay attention to any Errors displayed on the cloud shell (command line console)
    Check the statements that are printed after executing each command on cloud shell. If you see any Error in the these statements (usually, the word Error highlighted in bold red), then please stop and understand why the error happened (example a previous statement was wrong or missing). Try executing the command that printed the error again, if you are unable to resolve it yourself, PLEASE do call for help as mentors are available to assist you.
    Reminder: Any error that is ignored in any step may lead to unexpected results in later steps and will cause you to loose your precious time and progress! So please pay attention and ask your mentors for help as soon as you encounter any unexpected error.
3. Helpful commands for the console (Link:)
4. Print the value of an Environment variable echo $<name_of_environment_variable>
5. Prepend a filepath to the PATH environment variable:
export PATH=<file_path>:$PATH
6. $PWD - prints the current working directory. Use it to refer to a file_path that you want to point to from the directory you are currently in.

INTRO: 
Cloud Natural Language API lets you:
- Extract entities from text.
- Perform syntactic and sentiment analysis.
- Classify text into categories.

Overview of Steps:
- Create a Natural Language API request and call it using curl.
- Use the NL APIs text classification feature.
- Using text classification to understand a dataset of news articles. 


Steps:
1. Start GCP and open CloudShell:

    - Optional: List the active account: gcloud auth list
    - Optional: Show the currently used ProjectID: gcloud config list project
    - Optional: Set the default compute zone: gcloud config set compute/zone us-central1-f

2. Enable APIs and Services in GCP
Navigation Menu > APIs and Services > Dashboard: Enable APIs and Services.

3. Enable the Cloud Natural Language API
after above step search for 'language' in the search bar
Select the Cloud Natural Language API > Click the Enable button

4. Create an API Key (Required for making the request to API)
Navigation Menu > APIs and Services > Credentials: Create Credentials
Select API Key in the drop down menu.

5. Save the API Key in an environment variable (for ease of access)
```
export API_KEY=<your_api_key>
```

6. Classify a news article:
Using the NL APIs classifyText method, you can sort text data into categories with a single API call.
This method returns a list of content categories that are applicable in a text document.

The list of possible content categories (currently 700+) can be found at:
https://cloud.google.com/natural-language/docs/categories


- Create a request.json file in the Cloud Shell environment and add the following content:
```
{
  "document":{
    "type":"PLAIN_TEXT",
    "content":"A Smoky Lobster Salad With a Tapa Twist. This spin on the Spanish pulpo a la gallega skips the octopus, but keeps the sea salt, olive oil, pimentón and boiled potatoes."
  }
}
```

- Send this text to the NL APIs classifyText method using the curl request:
(Pass the API Key as a parameter in the querystring)
```
curl "https://language.googleapis.com/v1/documents:classifyText?key=${API_KEY}" \
-s -X POST -H "Content-Type: application/json" --data-binary @request.json
```
This will generate a response, which includes:

    { categories:
    [
        {
        name: '/Food & Drink/Cooking & Recipes',
        confidence: 0.85
        },
        {
        name: '/Food & Drink/Food/Meat & Seafood',
        confidence: 0.63
        }
    ]
    }
So the API returned 2 categories for this text. The confidence is also included.

7. Classify a large text dataset.
- Will use a public dataset of ~2225 BBC articles in 5 topic areas (Business, Entertainment, Politics, Sports, Tech)
http://mlg.ucd.ie/datasets/bbc.html

- A subset of these articles is available in a public Google Cloud storage bucket.
Each article is a .txt file

- Write a python script to read each text file from the Cloud storage bucket and send it to the classifyText endpoint of the NL API and store the results in a BigQuery table.

- To view one article (just to know the type of text to work with):
```
gsutil cat gs://text-classification-codelab/bbc_dataset/entertainment/001.txt
```

- Create a BigQuery table to store the results of text classification on the large text dataset.
Need a place to store the the text and the categories.

Navigation Menu > Big Query > Name of Project > Create Dataset
Give the name of data set as 'news_classification_dataset'

Click on name of dataset > Create Table
Give the following details for the table:

    Create From: empty table
    Name your table: article_data
    Add field and add the following 3 fields:
        - article_text (STRING)
        - category (STRING)
        - confidence (FLOAT)

- Create a Service Account to authenticate the use of NL API and Big Query from the python script.

Export name of Project as an environment variable:
```
export PROJECT=<project_name> 
```
Note: Get the *project_name* from the connection details in the qwiklabs Lab main page

Run the following commands from CloudShell to create service account:
```
gcloud iam service-accounts create my-account --display-name my-account

gcloud projects add-iam-policy-binding $PROJECT --member=serviceAccount:my-account@$PROJECT.iam.gserviceaccount.com --role=roles/bigquery.admin

gcloud iam service-accounts keys create key.json --iam-account=my-account@$PROJECT.iam.gserviceaccount.com

export GOOGLE_APPLICATION_CREDENTIALS=key.json
```

- Write a Python script:
Using the python module from google cloud
Create a file classify_text.py and copy the below script into it.
Note: Replace <YOUR_PROJECT> with your GCP Project ID 
**See line 6 of the script**

```
from google.cloud import storage, language, bigquery

# Set up our GCS, NL, and BigQuery clients
storage_client = storage.Client()
nl_client = language.LanguageServiceClient()
# TODO: replace YOUR_PROJECT with your project id below
bq_client = bigquery.Client(project='YOUR_PROJECT')

dataset_ref = bq_client.dataset('news_classification_dataset')
dataset = bigquery.Dataset(dataset_ref)
table_ref = dataset.table('article_data') # Update this if you used a different table name
table = bq_client.get_table(table_ref)

# Send article text to the NL API's classifyText method
def classify_text(article):
        response = nl_client.classify_text(
                document=language.types.Document(
                        content=article,
                        type=language.enums.Document.Type.PLAIN_TEXT
                )
        )
        return response

rows_for_bq = []
files = storage_client.bucket('text-classification-codelab').list_blobs()
print("Got article files from GCS, sending them to the NL API (this will take ~2 minutes)...")

# Send files to the NL API and save the result to send to BigQuery
for file in files:
        if file.name.endswith('txt'):
                article_text = file.download_as_string()
                nl_response = classify_text(article_text)
                if len(nl_response.categories) > 0:
                        rows_for_bq.append((article_text, nl_response.categories[0].name, nl_response.categories[0].confidence))

print("Writing NL API article data to BigQuery...")
# Write article text + category data to BQ
errors = bq_client.insert_rows(table, rows_for_bq)
assert errors == []
```

- Run the script:
```
python classify_text.py
```

Explanation of script:
    We're using the google-cloud Python client library to access Cloud Storage, the Natural Language API, and BigQuery. First, a client is created for each service; then references are created to the BigQuery table. files is a reference to each of the BBC dataset files in the public bucket. We iterate through these files, download the articles as strings, and send each one to the Natural Language API in our classify_text function. For all articles where the Natural Language API returns a category, the article and its category data are saved to a rows_for_bq list. When classifying each article is done, the data is inserted into BigQuery using insert_rows().

    Note: The Natural Language API can return more than one category for a document, but for this lab you're only storing the first category returned to keep things simple.

- Verify the data has been stored

Open BigQuery > Open the table: article_data

Update the Query in the unsaved query box to:
(Just added a * between SELECT and FROM)

```
SELECT * FROM `YOUR_PROJECT.news_classification_dataset.article_data`
```

See your data after this Query completes. Look for the category column by scrolling to right.

Category column contains the first category returned by the classifyText method of the NL API for that text.
Confidence: Value between 0 and 1 indicating how confident the API is that it categorized the text correctly. 

8. Analysing categorized news data in BigQuery
- Perform more complex queries on the categorized news data (Obtained after applying the classifyText method of the Natural Language API)

- Advanced Query1: Find which categories were the most common in the dataset.
```
SELECT
  category,
  COUNT(*) c
FROM
  `YOUR_PROJECT.news_classification_dataset.article_data`
GROUP BY
  category
ORDER BY
  c DESC
```

- Advanced Query2: Find articles matching specific categories like:
/Arts & Entertainment/Music or /Audio/Classical Music

```
SELECT * FROM `YOUR_PROJECT.news_classification_dataset.article_data`
WHERE category = "/Arts & Entertainment/Music & Audio/Classical Music"
```

- Advanced Query3: Get the articles for which NL API returned a confidence score for classification greater than 90%

```
SELECT
  article_text,
  category
FROM `YOUR_PROJECT.news_classification_dataset.article_data`
WHERE cast(confidence as float64) > 0.9
```

More:
Refer to BigQuery documentation to see what more queries you can do:
https://cloud.google.com/bigquery/docs/reference/standard-sql/functions-and-operators

To create visualizations for your news data check out the Data Studio quickstart for BigQuery:
https://cloud.google.com/bigquery/docs/visualize-data-studio

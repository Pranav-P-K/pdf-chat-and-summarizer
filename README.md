# PDF Chat and Summarizer

## Setup Instructions

``` bash
pip3 install virtualenv 
virtualenv my_env # create a virtual environment my_env
.\my_env\in\activate # activate my_env

python -m pip install -r PDF_Chat/requirements.txt
```

## Running the code

``` bash
cd PDF_Chat
docker build --no-cache -t build_chatbot_for_your_data .
docker run -p 8000:8000 build_chatbot_for_your_data
```

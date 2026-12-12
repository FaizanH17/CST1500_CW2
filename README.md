CST1510 Data App
1. The app is about:

A CST1510 data app that is a python application that enables users to search, view, sort and maanger data.
It also has a dashboard and an AI tool that can answer any querries to do with the dataset.
The role of the application is to ensure that working with data is more simple through a basic streamlit interface.

2. Dataset:
This has a GitHub repository, information such as repository names, licenses, programming languages and descriptions. 
Also the GitHub repository is public.

Data source: https://api.github.com/orgs/python/repos

3. How to run the application:

First you must install the require packages:
python -m pip install -r requirements.txt

Then fetch the data:
Week 08 - Pulling Real Data/LAB/fetch_data.py

Then load the data into the database:
python load_data.py

Finally you start the application:
streamlit run main.py

4. API KEY:

To use the Ask AI page, create a .streamlit/secrets.toml file and add your API key:

AI_API_KEY = "your-api-key-here"

Never upload or share your API key.

5. Project files:

FILE : Week 08 - Pulling Real Data/LAB/fetch_data.py
PURPOSE : Gets data from the GitHub API and saves it as a CSV file.

FILE : load_data.py
PURPOSE : Loads data into the database

FILE : main.py
PURPOSE: Runs the streamlit app

FILE : pages/
PURPOSE : Has all the pages of the application

FILE : app_model/
PURPOSE : This has the login, AI code and the database

FILE : requirements.txt
PURPOSE : Lists the needed python packages.

5. Final Testing Checklist:

Register a new user and log in.

Check that the Data page works.

Test searching and sorting.

Check that Dashboard charts and filters work.

Test adding, editing and deleting records.

Ask the AI three questions about the dataset.

Check that the application runs without errors.

Check that private files such as secrets.toml are not uploaded to GitHub.

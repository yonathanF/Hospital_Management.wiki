# Hospital Management System
#### Class project for CS 6750 

### Setup
1. Make sure you have pip (check version, current version is 9.0) 
```python 
pip -V 
```

2. Install all packages
```python 
pip install -r requirements.txt
```
### Reproducing Our Work 
1. Make sure you have a local MySQL instance running on port 3306. Adjust the username/password in `HospitalManagement/HospitalManagement/settings.py`
3. Migrate Django into MySQL for its session and related data. Use:
 ```
python manage.py makemigrations # to make the migrations 
python manage.py migrate  #to apply the migrations
```
2. Use the SQL code in `HospitalManagement/SqlFiles/create_tabel.sql` to create the custom tables 
3. Use the SQL code in `HospitalManagement/SqlFiles/insert_dummy_data.sql` to insert dummy data
4. Start the development server with: `python manage.py runserver`
5. Go to `localhost:8000`  to access the landing page. See video [here](https://www.youtube.com/results?search_query=hospital+database+management+system++-+Database+Project) for a walk-through. 
# Helpful commands 
- Running tests [go the right folder first] 
```python
python -m unittest test
```
- Running coverage (see coverage of the repair folder for example)
```python 
coverage run --source=source_py_file -m unittest test 
```

- Then use this to generate the html and view the report in your browser 
```python
coverage html
```

- To get style suggestions etc (if your IDE doesn't have a plugin)
```python 
pep8 python_file.py
```

- To update all your branches 
```
git pull --all 
```

- To see your branches 
```
git branch
```



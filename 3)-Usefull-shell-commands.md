# Data cleaning

### find certain directories
```
# returns all directories paths with the given base name inside the given directory
find directory_name -type d -name base_name

# remove the above found directories
find directory_name -type d -name base_name -exec rm -r "{}" \;
```

### find certain file types
```
# returns all png files inside the given directory
find directory_name -type f -iname '*.png'

# remove the above found files
find directory_name -type f -iname '*.png' -exec rm -r "{}" \;
```
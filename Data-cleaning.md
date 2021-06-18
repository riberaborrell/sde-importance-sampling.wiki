```
# returns all directories paths with the given base name inside the given directory
find directory_name -type d -name base_name

# remove the above found directories
find directory_name -type d -name base_name -exec rm -r "{}" \;
```
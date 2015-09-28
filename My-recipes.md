# How to delete .git files recursively:

find . | grep .git | xargs rm -rf

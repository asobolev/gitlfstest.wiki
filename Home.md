Welcome to the gitlfstest wiki!

Git LFS Server

- uses HTTP REST API (POST/PUT) to store files
- there is a test server implementation available (written in Go) https://github.com/github/git-lfs
- when large file is changed, a completely new version of the file is saved
- if the file is a copy of another file no new file is submitted
- POST is sent for each file
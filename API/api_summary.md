# API Summary

## What is a REST API?

A REST API is a way for programs to talk to each other over the internet using normal web addresses (URLs). A program sends a request, such as GET, to a URL, and the server sends back data, usually in JSON format. This is how apps get information such as a user profile without opening a web page.

## HTTP status codes observed

- **200 OK:** the request worked and the server returned the data. I got 200 when I requested my own GitHub profile.
- **404 Not Found:** the server could not find what I asked for. I got 404 when I requested a user name that does not exist.

## The jq filter I used

    jq '{name:.name, repos:.public_repos, followers:.followers, joined:.created_at}'

- jq reads JSON and lets me pick out only the fields I want.
- The curly braces { } build a new, smaller JSON object.
- name:.name takes the name field and keeps it under the label name.
- repos:.public_repos takes public_repos and shows it as repos.
- followers:.followers takes the number of followers.
- joined:.created_at takes the account creation date and shows it as joined.

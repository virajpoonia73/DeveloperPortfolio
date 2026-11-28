# API Integration Summary

## 1. What is a REST API?

A REST API allows different software applications
to communicate with each other over the internet.
It uses HTTP methods to request and exchange data.

## 2. HTTP Status Codes

- 200: The request was successful.
- 404: The requested resource was not found.

## 3. GitHub API

The GitHub API was used to retrieve public profile
information.

The jq filter used was:

jq '{name: .name, repos: .public_repos,
followers: .followers, joined: .created_at}'

## 4. Fields Extracted

- name: GitHub user's name.
- repos: Number of public repositories.
- followers: Number of followers.
- joined: Account creation date.

## 5. JSONPlaceholder API

The JSONPlaceholder API was used to retrieve
sample posts.

The following command was used to count records:

jq 'length' API/sample_posts.json

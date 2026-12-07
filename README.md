# README

> [!NOTE]
> This demo is retired and the repository is archived. The Trix field now lives on the posts of the
> [main demo](https://main.avodemo.com/avo/resources/posts/new) ([source](https://github.com/avo-hq/main.avodemo.com)).

This is a minimal reproduction to show thow Avo works with Action Text and Trix

## Installation

```bash
git clone https://github.com/avo-hq/trix-field-demo
cd trix-field-demo
bundle install
bin/rails server
```

### Commands we ran to set up this repo.

```bash
rails new trix-field-demo
cd trix-field-demo
bin/rails action_text:install
bin/rails app:template LOCATION='https://avohq.io/app-template'
```
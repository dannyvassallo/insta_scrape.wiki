### Creating a CSV from Instascrape

First:

```shell
mkdir instascrape_csv && touch Gemfile && touch insta.rb
cd instascrape_csv
```

In `Gemfile`:

```
source 'https://rubygems.org'

gem 'insta_scrape'
```

Then in `insta.rb`

```ruby
require "csv"
require "insta_scrape"

def appendRowToCsv(row)
  CSV.open("instagram_posts.csv", "a+",) do |csv|
    csv << row
  end
end

# create headers
appendRowToCsv(['image', 'link']);

# iterate through posts appending each new photo to csv
scrape_result = InstaScrape.hashtag("test") #change the scrape method / tag to what you want
scrape_result.each do |post|
  appendRowToCsv([post.image, post.link])
end
```

Finally:

```shell
bundle install && ruby insta.rb
```
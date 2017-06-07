
![](https://camo.githubusercontent.com/ce32bc8bc6f477dc49372db64f43891083999df1/68747470733a2f2f73332d75732d776573742d322e616d617a6f6e6177732e636f6d2f696e7374617363726170652f696e7374617363726170656c6f676f2e706e67)
### Creating a CSV from Instascrape

First:

```shell
mkdir instascrape_csv && cd instascrape_csv && touch Gemfile && touch insta.rb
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
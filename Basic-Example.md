![](https://camo.githubusercontent.com/ce32bc8bc6f477dc49372db64f43891083999df1/68747470733a2f2f73332d75732d776573742d322e616d617a6f6e6177732e636f6d2f696e7374617363726170652f696e7374617363726170656c6f676f2e706e67)
## How To Use

You'll probably want to use the [whenever](https://github.com/javan/whenever) gem or something similar in order to create hashtag widgets like you once could. Scheduling a job (polling) and storing each post's information in your database/cache is one way to do it.


Standard Hashtag Scrape Example:
```ruby
#basic use case
scrape_result = InstaScrape.hashtag("test")
scrape_result.each do |post|
  puts post.image
  puts post.link
  puts post.text
end
```

Long Scrape a hashtag and get additional metadata:
```ruby
#you can set include_meta_data to false if
#you want to speed up the scrape
scrape_result = InstaScrape.long_scrape_hashtag('test', 1, include_meta_data: true)
scrape_result.each do |post|
  puts post.image
  puts post.link
  puts post.text
  puts post.date
  puts post.username
  puts post.hi_res_image
end
```
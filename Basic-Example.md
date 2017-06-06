![](https://camo.githubusercontent.com/ce32bc8bc6f477dc49372db64f43891083999df1/68747470733a2f2f73332d75732d776573742d322e616d617a6f6e6177732e636f6d2f696e7374617363726170652f696e7374617363726170656c6f676f2e706e67)
### Basic Example

```ruby
#basic use case

#scrape_result = InstaScrape.user_info_and_posts("foofighters").posts
#scrape_result = InstaScrape.user_posts("foofighters")
scrape_result = InstaScrape.hashtag("test")
scrape_result.each do |post|
  puts post.image
  puts post.link
  puts post.text
end
```
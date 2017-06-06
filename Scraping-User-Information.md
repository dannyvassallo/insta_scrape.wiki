![](https://camo.githubusercontent.com/ce32bc8bc6f477dc49372db64f43891083999df1/68747470733a2f2f73332d75732d776573742d322e616d617a6f6e6177732e636f6d2f696e7374617363726170652f696e7374617363726170656c6f676f2e706e67)
### Scraping User Info

All user information is accessible using dot notation.
If we run:
```ruby
u = InstaScrape.user_info("foofighters")
```
We then have access to the following attributes:
```ruby
u.image
#returns => "https://instagram.fewr1-2.fna.fbcdn.net/t51.2885-19/11856782_370180896524950_961003442_a.jpg"
u.post_count
#returns => "305"
u.follower_count
#returns  => "1.5m"
u.following_count
#returns => "35"
u.description
#returns => "Foo Fighters Rock band smarturl.it/sonic-highways"

#and in the event you'd need it
u.username
#returns => "foofighters"
```

Each of these attributes is accessible using the methods listed above as well.

Using `u = InstaScrape.user_info_and_posts("foofighters")` will give access to the `u.posts` attribute and can be iterated through.
The example above covers this.
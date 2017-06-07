
![](https://camo.githubusercontent.com/ce32bc8bc6f477dc49372db64f43891083999df1/68747470733a2f2f73332d75732d776573742d322e616d617a6f6e6177732e636f6d2f696e7374617363726170652f696e7374617363726170656c6f676f2e706e67)
#### Available methods

Long scrape method take two arguments -- (hashtag || username, time_in_seconds)
Each other method accepts only one argument - a hashtag or a username.

An additional feature has been added to grab some extra meta information (dates) from the posts.
While this feature makes the scrape perform much slower, you can opt in to using it with
the following option as a second or third argument on most methods:

`include_meta_data: true`

For Example:

```ruby
InstaScrape.hashtag("foofighters", include_meta_data: true)

#OR

InstaScrape.long_scrape_hashtag("foofighters", 30, include_meta_data: true)
```

If you run the methods regularly, you won't get additional meta information.

#### Long Scrape Methods / Examples
```ruby
#These can take a while but produce the best results
#I would recommend running a background job to pull these scrapes

#long scrape a user and their posts
#depending on how long you run the scrape
#you can pull an entire user profile and all of their posts
#30 seconds is enough for a casual user (maybe less)
InstaScrape.long_scrape_user_info_and_posts('foofighters', 30)
#this does the same without pulling user info BUT includes extra meta
InstaScrape.long_scrape_user_posts('foofighters', 1, include_meta_data: true)

#pull all posts from a hashtag with no extra meta
#infinite scroll will run as long as the time passed in
InstaScrape.long_scrape_hashtag('test', 1, include_meta_data: false)
#=> > approx 1k instagram posts
```

#### Regular Methods
```ruby
#scrape a hashtag for as many results as possible
InstaScrape.hashtag("test")
#scrape all user info
InstaScrape.user_info("foofighters")
#scrape all user info and posts
InstaScrape.user_info_and_posts("foofighters")
#scrape just a users posts (as many as possible)
InstaScrape.user_posts('foofighters', include_meta_data: true)
#scrape a users follower count
InstaScrape.user_follower_count("foofighters")
#scrape a users following count
InstaScrape.user_following_count("foofighters")
#scrape a users post count
InstaScrape.user_post_count("foofighters")
#scrape a users description
InstaScrape.user_description("foofighters")
```


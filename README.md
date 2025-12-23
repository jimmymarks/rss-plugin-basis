## How it works 

The aggregator base plugin will gather feed items from any RSS feed you enter, or as many as 50 feeds. I only need the one feed. 

When the feed gets updated, the plugin: 

1. Sends the feed items to the "Feed to Post" plugin
2. That plugin parses the text into the header, audio element, body elements, etc. for a given podcast ep.
3. The plugin saves the podcast ep as its own content type ("Episode", in this case).

It's always been a little over-powered for my needs. What I would want it to do, ideally, is gather the info in the feed, give me a Title, Summary line (for SEO), the body content of the feed item, save any images that might be fed in, and post as an Episode content type. 

It has extra bells and whistles that aren't exactly imperative. Biggest thing is dependability; the fact that there are two plugins working together actually has hampered one or the other from working properly from time to time. 

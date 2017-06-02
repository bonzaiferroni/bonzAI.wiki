It has been about 6 months since I released my first version of Traveler, and in the meantime I have been looking for ways to improve it. 

# Features

# Performance

The basic algorithm that traveler uses hasn't changed much, so I wasn't expecting huge differences in performance (TL;DR: I didn't find any). In order to support a more efficient memory footprint I wanted to rule out that the only-as-needed memory serialization did not add too much overhead.

I will follow the same battery of tests that I used in my examination of [travelTo vs. moveTo](https://github.com/bonzaiferroni/bonzAI/wiki/Improving-on-moveTo's-efficiency);

## Short distances: Path length ~20
![Short distances](http://i.imgur.com/AYzph4T.gif)

![](http://i.imgur.com/s9S3eH3.png)


Gems needed for work: 
```ruby
require "pry"
require "rest-client"
require "nokogiri"
```
Your task is to write a script that does all the following:
1. Get the HTML from https://point.md/ru homepage.
2. Print out a hash where `keys` are the first 10 news (pic.`A`) headers from that page and `values` are the news picture URLs (pic.`B`).
![](https://psv4.userapi.com/c848132/u10852092/docs/d1/80e1c9070bb0/Screenshot_2019-03-15_at_1_29_00_PM.png?extra=VJ3y7mm8xCMrfLEFhMyZ3DQHNvpzHo2EIHrjNqo9DlCnBhkOWkxh9dgOgw55qpJ4H4JyKUgdb_4ePp3LbaIhzexT40g1JoAq8H7LnwhCA0xTpgP0D9jV0D_fp_sYWz2Fiz3a6b0VibNSZZu7mKm3EdI)
![](https://psv4.userapi.com/c848216/u10852092/docs/d7/7941ecb2b665/Screenshot_2019-03-15_at_1_06_55_PM.png?extra=t7upA0TmeJdpKYjSMjrPdqqt-Xfpnsk94kZ6wA0IUmmAD5qXu_BhsIIeoGMNJCbP8hw0arBtkZM8qMgQTwbVQFF2UftsSkxc648e8igHetw1RqVPKiUjg-xq7mJXx7_xMCz4T0HLZ6sCiKLK-dlOF4A)
3. Also, your script should save all those pictures in the same directory where your script is located. Each picture file name should correspond to the key name it belongs to.
![](https://psv4.userapi.com/c848424/u10852092/docs/d8/1d9541377379/Screenshot_2019-03-15_at_1_10_00_PM.png?extra=mAVC7yXhQ_khmBb3j6SOi5CROTumk80KtnJi18pE8MSvmCpZFoTk7HLaZGp9MUtoKIGLotJrmISAbYlf0B8ic7KT6eP22az-Cn8nzF87mD8sCgY1XsHjy6Xo7222wXfkPu9E9QNsv2OlRl5YMj1jGL4)
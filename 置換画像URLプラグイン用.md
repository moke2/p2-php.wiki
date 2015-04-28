# twitterの画像
これ絶対1個で済む用に書けそうな気がするんだけど、私には無理だった…

    Match＝https?://pbs\.twimg\.com/media/(.*?):(.*)$
    Replace＝http://pbs.twimg.com/media/$1:orig
    Match＝https?://pbs\.twimg\.com/media/(.*?)$
    Replace＝http://pbs.twimg.com/media/$1:orig

# Vine
http://anago.2ch.net/test/read.cgi/software/1426940268/866

    Match＝^https?://vine\.co/v/([\w^_]+).*$
    Replace＝<a href="$ime_url" target="_blank">$str</a><br> <iframe src="https://vine.co/v/\1/embed/simple" width="320" height="320" frameborder="0"></iframe>
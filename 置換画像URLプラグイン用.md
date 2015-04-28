# twitterの画像
これ絶対1個で済む用に書けそうな気がするんだけど、私には無理だった…

    Match＝https?://pbs\.twimg\.com/media/(.*?):(.*)$
    Replace＝http://pbs.twimg.com/media/$1:orig
    Match＝https?://pbs\.twimg\.com/media/(.*?)$
    Replace＝http://pbs.twimg.com/media/$1:orig


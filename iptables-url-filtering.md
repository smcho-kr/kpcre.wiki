To filter **only** "http://www.xnsystems.com/" at the gateway while forwarding the packets,

    iptables -A FORWARD -p tcp --dport 80 -m string --string "/\/ .+Host: www.xnsystems.com/si" --algo pcre -j DROP

or if you want to filter all the URLs which starts with "http://www.xnsystems.com/"

    iptables -A FORWARD -p tcp --dport 80 -m string --string "/\/.+Host: www.xnsystems.com/si" --algo pcre -j DROP


If you have any questions on how to filter HTTP requests with kpcre module, feel free to ask. :)
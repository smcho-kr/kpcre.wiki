When you access "http://www.xnsystems.com/" through web browser, the typical content of the packet looks this:

    GET / HTTP/1.1
    User-Agent: Wget/1.14 (linux-gnu)
    Accept: */*
    Host: www.xnsystems.com
    Connection: Keep-Alive

To filter **only** "http://www.xnsystems.com/" at the gateway while forwarding the packets,

    iptables -A FORWARD -p tcp --dport 80 -m string --string "/\/ .+Host: www.xnsystems.com/si" --algo pcre -j DROP

or if you want to filter all the URLs which start with "http://www.xnsystems.com/"

    iptables -A FORWARD -p tcp --dport 80 -m string --string "/\/.+Host: www.xnsystems.com/si" --algo pcre -j DROP

The 's' option must be specified for '.' which means any character to include new line character. (by default, it doesn't)

If you have any questions on how to filter HTTP requests with kpcre module, feel free to ask. :)
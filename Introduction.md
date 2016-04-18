Welcome to the kpcre wiki!

This project provides a full-fledged PCRE(Perl Compatible Regular Expression) library kernel module.  
The original library is the well known PCRE2(http://www.pcre.org) package which provides SLJIT support.

I had to put in an extra effort to make PCRE2 work in the kernel, because the original code consumes too much stack and the kernel has small stack.
I also ported SLJIT code to the kernel to maintain PCRE-JIT support in the kernel.
You can make use of PCRE kernel module, when you need PCRE library functions while programming inside the Linux kernel.
It provides all the PCRE2 functions along with JIT support.

Based on the PCRE kernel module, I made two new text search engine which can be used in iptables as well as other places in the kernel. The first one is PCRE search engine and the second one is REGEX search engine.

After installing PCRE LKM(libpcre2-x.ko) and PCRE text search engine(ts_pcre.ko), you can filter packets using PCRE syntax like this. ( netfilter string module make use of text search modules inside the kernel )

    iptables -A INPUT -p icmp -m string \
    --string "/(?>(a)|)*?(?>(a)|)+?(?>(a)|)??x/smi" --algo pcre -j DROP

The regex pattern is give in the format:

    /<regex>/options
    , where accepted options are [A|E|G|i|m|s|x] as in snort pcre rules.


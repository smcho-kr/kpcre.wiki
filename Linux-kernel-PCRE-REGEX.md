This project provides a full-fledged PCRE(Perl Compatible Regular Expression) library kernel module.  
The original library is the well known PCRE2(http://www.pcre.org) package.

Besides porting related stuff, additional modification of the original code was needed to make PCRE2 work inside the kernel because while the kernel has small stack, the original code consumes too much stack.
SLJIT code was also ported to maintain PCRE-JIT support inside the kernel.
You can make use of this kernel library module, when you need PCRE functions while programming inside the Linux kernel.
It provides all the PCRE2 functions along with JIT support.

Based on the PCRE kernel module, two new text search engines were made which can be used in iptables as well as other places in the kernel. The first one is PCRE text search engine and the second one is REGEX text search engine.

After installing PCRE LKM(libpcre2-x.ko) and PCRE text search engine(ts_pcre.ko), you can filter packets using PCRE syntax like this. ( Netfilter string module makes use of text search modules inside the kernel )

    iptables -A INPUT -p icmp -m string \
    --string "/(?>(a)|)*?(?>(a)|)+?(?>(a)|)??x/smi" --algo pcre -j DROP

The regex pattern is give in the format:

    /<regex>/options
    , where accepted (pcre2 compile) options are [A|E|G|i|m|s|x] as in snort pcre rules.

    A: PCRE2_ANCHORED
    E: PCRE2_DOLLAR_ENDONLY
    G: PCRE2_UNGREEDY
    i: PCRE2_CASELESS
    m: PCRE2_MULTILINE
    s: PCRE2_DOTALL
    x: PCRE2_EXTENDED

There is also a POSIX REGEX text search engine.

    iptables -A INPUT -p icmp -m string \
    --string "/\b[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}\b/smi" --algo regex -j DROP

The regex pattern is give in the format:

    /<regex>/options
    , where accepted options are [N|G|f|p|i|m|s|x|1|2|3].

    N: REG_NOSUB
    G: REG_UNGREEDY
    f: REG_UTF
    p: REG_UCP
    i: REG_ICASE
    m: REG_NEWLINE
    s: REG_DOTALL
    x: REG_EXTENDED
    1: REG_NOTBOL
    2: REG_NOTEOL
    3: REG_NOTEMPTY

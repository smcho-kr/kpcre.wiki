First, [**download the library kernel modules and install them**](https://github.com/xnsystems/kpcre/wiki/Step-by-step-installation-guide).

After installing PCRE LKM(libpcre2-x.ko) and REGEX text search engine(ts_regex.ko), you can filter packets using REGEX syntax like this. ( Netfilter string extension makes use of text search kernel modules. )

    iptables -A INPUT -p icmp -m string \
    --string "/\b[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}\b/smi" --algo regex -j DROP

The regex pattern is give in the format:

    /<regex>/options
    , where accepted options are [N|G|f|p|i|m|s|x|1|2|3].

    N: REG_NOSUB
    Do not report the position of matches.

    G: REG_UNGREEDY
    Quantifiers are non-greedy by default; adding `?` makes them greedy.

    f: REG_UTF
    Treat the pattern and subject as UTF-encoded text; both must contain valid UTF data.

    p: REG_UCP
    Use Unicode character properties for character classes such as \w and \d.

    i: REG_ICASE
    Do not differentiate case.

    m: REG_NEWLINE
    Match-any-character operators don't match a newline.

    s: REG_DOTALL
    The dot (.) also matches newline characters.

    x: REG_EXTENDED
    Use POSIX Extended Regular Expression syntax when interpreting regex.
    If not set, POSIX Basic Regular Expression syntax is used.

    1: REG_NOTBOL
    The match-beginning-of-line operator always fails to match (but see the compilation flag REG_NEWLINE above).
    This flag may be used when different portions of a string are passed to regexec() and the beginning of the string
    should not be interpreted as the beginning of the line.

    2: REG_NOTEOL
    The match-end-of-line operator always fails to match (but see the compilation flag REG_NEWLINE above).

    3: REG_NOTEMPTY
    Do not accept an empty match; the matched text must contain at least one character.

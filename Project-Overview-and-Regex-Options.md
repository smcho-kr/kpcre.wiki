# Linux Kernel PCRE REGEX

For native nftables `regex "PATTERN"`, TCP/UDP inspection and configurable TCP
windows, see the [Native nftables Regex guide](https://github.com/smcho-kr/kpcre/wiki/Native-nftables-Regex).
For iptables connection-aware inspection, see the [IDS Module Guide](https://github.com/smcho-kr/kpcre/wiki/IDS-Module-Guide).
The older text-search interfaces and their pattern options are described below.

This project delivers a full-featured PCRE (Perl Compatible Regular Expressions) kernel module for the Linux kernel.
It is based on the well-known PCRE2 library (http://www.pcre.org/).

In addition to general porting work, the original code required further modification to operate correctly within the kernel environment, as PCRE2 relies heavily on stack usage while the Linux kernel provides only a limited stack.
To preserve PCRE-JIT functionality, the SLJIT code was also ported into the kernel.
This kernel library module can be used whenever PCRE functionality is required while developing code inside the Linux kernel.
It offers the complete PCRE2 API along with support for JIT (Just-In-Time) compilation.

Building on this PCRE kernel module, two new text search engines were developed for use in iptables as well as other kernel subsystems.
The first is the PCRE text search engine, and the second is the REGEX text search engine.

For detailed instructions on building and installing the kernel modules, please refer to the [installation guide] https://github.com/smcho-kr/kpcre/wiki/Step-by-step-installation-guide).

Once the PCRE LKM (libpcre2-x.ko) and the PCRE text search engine (ts_pcre.ko) are installed, packet filtering using PCRE syntax becomes available, as shown below.
The Netfilter string extension utilizes these text search kernel modules.

    iptables -A FORWARD -p tcp --dport 80 -m string \
    --string "/\/documents\/.+Host: www.example.com/si" --algo pcre -j DROP

The regex pattern is give in the format:

    /<regex>/options
    , where accepted options are [A|E|G|i|m|s|x] as in _Snort_ PCRE rules.

    A: PCRE2_ANCHORED
    If this option is set, the pattern is forced to be "anchored", that is, it is constrained to match only
    at the first matching point in the string that is being searched.

    E: PCRE2_DOLLAR_ENDONLY
    If this option is set, a dollar metacharacter in the pattern matches only at the end of the subject string.
    Without this option, a dollar also matches immediately before a newline at the end of the string
    (but not before any other newlines). The PCRE2_DOLLAR_ENDONLY option is ignored if PCRE2_MULTILINE is set.

    G: PCRE2_UNGREEDY
    This option inverts the "greediness" of the quantifiers so that they are not greedy by default,
    but become greedy if followed by "?". 

    i: PCRE2_CASELESS
    If this option is set, letters in the pattern match both upper and lower case letters in the subject.
    It can be changed within a pattern by a (?i) option setting.

    m: PCRE2_MULTILINE
    By default, for the purposes of matching "start of line" and "end of line", PCRE2 treats the subject string as
    consisting of a single line of characters, even if it actually contains newlines. The "start of line" metacharacter
    (^) matches only at the start of the string, and the "end of line" metacharacter ($) matches only at the end of the
    string, or before a terminating newline (except when PCRE2_DOLLAR_ENDONLY is set).
    Note, however, that unless PCRE2_DOTALL is set, the "any character" metacharacter (.) does not match at a newline.

    s: PCRE2_DOTALL
    If this option is set, a dot metacharacter in the pattern matches any character, including one that indicates
    a newline. However, it only ever matches one character, even if newlines are coded as CRLF.
    Without this option, a dot does not match when the current position in the subject is at a newline.
    This option is equivalent to Perl's /s option, and it can be changed within a pattern by a (?s) option setting.
    A negative class such as [^a] always matches newline characters, independent of the setting of this option.

    x: PCRE2_EXTENDED
    If this option is set, most white space characters in the pattern are totally ignored except when escaped or
    inside a character class. However, white space is not allowed within sequences such as (?> that introduce various
    parenthesized subpatterns, nor within numerical quantifiers such as {1,3}.
    Ignorable white space is permitted between an item and a following quantifier and between a quantifier and
    a following + that indicates possessiveness.

There is also a POSIX REGEX text search engine.

    iptables -A FORWARD -p tcp --dport 80 -m string \
    --string "/\/documents\/.+Host: www.example.com/si" --algo regex -j DROP

The regex pattern is give in the format:

    /<regex>/options
    , where accepted options are [N|G|f|p|i|m|s|x|1|2|3].

    N: REG_NOSUB
    Do not report position of matches.

    G: REG_UNGREEDY
    Quantifiers are non-greedy by default; adding `?` makes them greedy.

    f: REG_UTF
    Treat the pattern and subject as UTF-encoded text; both must contain valid UTF data.

    p: REG_UCP
    Use Unicode character properties for character classes such as `\w` and `\d`.

    i: REG_ICASE
    Do not differentiate case.

    m: REG_NEWLINE
    Match-any-character operators don't match a newline.

    s: REG_DOTALL
    The dot (`.`) also matches newline characters.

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

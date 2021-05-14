- [Gentoo wiki](https://wiki.gentoo.org/wiki/ACCEPT_KEYWORDS)
- [Gentoo knowledge base](https://wiki.gentoo.org/wiki/Knowledge_Base:Accepting_a_keyword_for_all_packages)

Global unstable keywords
```bash
grep -Pi accept_keywords /etc/portage/make.conf
ACCEPT_KEYWORDS="~amd64"
```
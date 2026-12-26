
<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.png">
  <img src="./assets/logo.png" width="200" alt="XMPP logo">
</picture>
<h1> Yet Another XMPP Server Comparison </h1>

<sub>Comparison of public XMPP (Jabber) servers: where they run, whether clients can connect, whether registration is open and how they authenticate. Built with Hugo.</sub>

<kbd>🔐 Security</kbd> <kbd>🌍 Jurisdiction</kbd> <kbd>📝 Registration</kbd> <kbd>🔗 Federation</kbd> <kbd>🖧 Infrastructure</kbd> <kbd>🔎 Site</kbd>

![GitHub Stars](https://img.shields.io/github/stars/cyberanchor/xmppDB?color=green&style=social)
![GitHub Forks](https://img.shields.io/github/forks/cyberanchor/xmppDB?color=green&style=social)
![GitHub Issues](https://img.shields.io/github/issues/cyberanchor/xmppDB?color=green&style=flat-square)
![GitHub Pull Requests](https://img.shields.io/github/issues-pr/cyberanchor/xmppDB?color=green&style=flat-square)
![GitHub Contributors](https://img.shields.io/github/contributors/cyberanchor/xmppDB?color=green&style=flat-square)

[![Hugo](https://img.shields.io/badge/Hugo-FF4088?logo=hugo&logoColor=white&style=flat-square)](https://gohugo.io/)
[![XMPP](https://img.shields.io/badge/XMPP-002B5C?logo=xmpp&logoColor=white&style=flat-square)](https://xmpp.org/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white&style=flat-square)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white&style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black&style=flat-square)
[![YAML](https://img.shields.io/badge/data-YAML-CB171E?logo=yaml&logoColor=white&style=flat-square)](./data/servers/)
![JSON](https://img.shields.io/badge/JSON-000000?logo=json&logoColor=white&style=flat-square)

🔗 <a href="https://cyberanchor.github.io/xmppDB/site/public/"><b>site</b></a>

</div>

> **Based on:** [XMPP Providers](https://providers.xmpp.net/) ([data](https://data.xmpp.net/providers/v2/providers.json), CC0-1.0) | [compare-all](https://providers.xmpp.net/compare-all/)

> **Data:** every server is stored in YAML: [`data/servers/`](./data/servers/) ([fields](./data/README.md)), [servers.csv](https://cyberanchor.github.io/xmppDB/site/public/servers.csv), [servers.json](https://cyberanchor.github.io/xmppDB/site/public/servers.json), plain lists [`xmpp_domain_list.txt`](./xmpp_domain_list.txt) and [`xmpp_ip.txt`](./xmpp_ip.txt)


## XMPP servers
Every server was checked automatically: DNS and SRV records, a client (C2S) and a server (S2S) stream, STARTTLS, SASL mechanisms and in-band registration (XEP-0077). No account was registered. Servers listed by [XMPP Providers](https://providers.xmpp.net/) also carry its curated details on the site.

Status: 🟢 clients can connect · 🟡 federation only (S2S) · 🔴 offline · ⏳ not checked · ❌ domain gone. Registration: ✅ in-band · 🌐 web page · 🔒 closed.

| Status | Domain                                                              | Flag | Registration |
|--------|---------------------------------------------------------------------|------|--------------|
| 🟢     | 0-chan.ru                                                           | 🇫🇷   | 🔒           |
| 🟢     | 00dani.me                                                           | 🇺🇸   | ✅           |
| 🔴     | 01337.io                                                            | 🇩🇪   |              |
| 🟢     | 076.moe                                                             | 🇯🇵   | 🔒           |
| 🔴     | 07f.de                                                              | 🇳🇱   |              |
| 🔴     | 0day.best                                                           | 🇨🇦   |              |
| 🟢     | 0day.im                                                             | 🇩🇪   | ✅           |
| 🟢     | 0day.la                                                             | 🇩🇪   | ✅           |
| ❌     | ~~0nj4bs3c.at~~                                                     | ❓   |              |
| 🟢     | 0nl1ne.at                                                           | 🇩🇪   | ✅           |
| ❌     | ~~0nl1ne.cc~~                                                       | ❓   |              |
| 🔴     | 0x0.st                                                              | 🇩🇪   |              |
| 🟡     | 0x4a42.net                                                          | 🇩🇪   |              |
| 🟢     | 0x7b.de                                                             | 🇩🇪   | 🔒           |
| 🔴     | 0xbd.space                                                          | 🇩🇪   |              |
| 🟢     | 0xd34df00d.me                                                       | 🇺🇸   | 🔒           |
| 🔴     | 101.ms                                                              | 🇵🇹   |              |
| 🔴     | 101.wf                                                              | 🇵🇹   |              |
| 🟢     | 10112.in                                                            | 🇩🇪   | 🔒           |
| ❌     | ~~1337.lgbt~~                                                       | ❓   |              |
| 🔴     | 1488.io                                                             | 🇺🇸   |              |
| 🔴     | 17network.net                                                       | 🇧🇬   |              |
| 🟢     | 2n3904.net                                                          | 🇺🇸   | ✅           |
| 🔴     | 31337.life                                                          | 🇺🇸   |              |
| 🟢     | 31337.one                                                           | 🇸🇪   | ✅           |
| 🟢     | 3o3g.net                                                            | 🇩🇪   | ✅           |
| 🟡     | 3orn3vk7o57bjamf.myfritz.net                                        | 🇩🇪   |              |
| 🟢     | 3v6.net                                                             | 🇳🇱   | ✅           |
| 🟢     | 404.city                                                            | 🇨🇦   | ✅           |
| 🟢     | 420blaze.it                                                         | 🇷🇸   | 🔒           |
| ❌     | ~~420chat.me~~                                                      | ❓   |              |
| 🔴     | 47.244.130.192                                                      | 🇭🇰   |              |
| 🟢     | 4ept.net                                                            | 🇺🇸   | ✅           |
| 🟢     | 4gh.eu                                                              | 🇫🇮   | ✅           |
| 🟢     | 4nuts.de                                                            | 🇩🇪   | 🔒           |
| 🔴     | 4safety.cz                                                          | 🇨🇿   |              |
| 🔴     | 52.77.238.158                                                       | 🇸🇬   |              |
| 🟢     | 5222.de                                                             | 🇩🇪   | ✅           |
| 🟡     | 5222.im                                                             | 🇩🇪   |              |
| 🟢     | 5cht.xyz                                                            | 🇺🇸   | ✅           |
| ❌     | ~~616.pub~~                                                         | ❓   |              |
| 🔴     | 66tr.ee                                                             | 🇺🇸   |              |
| 🟢     | 7o7.cx                                                              | 🇵🇱   | 🔒           |
| ❌     | ~~7xjabberd.org~~                                                   | ❓   |              |
| ⏳     | 8388607.xyz                                                         | 🇨🇱   |              |
| 🟢     | 8floor.org                                                          | 🇷🇺   | 🔒           |
| 🟢     | 9mmtylenol.me                                                       | 🇺🇸   | 🔒           |
| ❌     | ~~9nu.org~~                                                         | ❓   |              |
| 🟢     | a-lec.org                                                           | 🇫🇷   | ✅           |
| ❌     | ~~a-z.win~~                                                         | ❓   |              |
| 🟢     | a3.pm                                                               | 🇫🇮   | ✅           |
| 🟢     | abigisp.com                                                         | 🇺🇸   | 🔒           |
| 🔴     | abysmal.mx                                                          | 🇸🇪   |              |
| 🔴     | abzieher.net                                                        | 🇨🇭   |              |
| 🟡     | account.conversations.im                                            | 🇩🇪   |              |
| 🔴     | aceno.de                                                            | 🇩🇪   |              |
| ❌     | ~~acetona.mikata.ru~~                                               | ❓   |              |
| 🟢     | achern23.org                                                        | 🇩🇪   | 🔒           |
| ❌     | ~~acorns.info~~                                                     | ❓   |              |
| 🟢     | ad5ey.net                                                           | 🇺🇸   | 🔒           |
| 🟢     | adamcik.at                                                          | 🇩🇪   | 🔒           |
| 🔴     | adamflott.com                                                       | 🇺🇸   |              |
| 🔴     | addonfz.xyz                                                         | 🇨🇦   |              |
| 🟢     | advmapper.com                                                       | 🇺🇸   | ✅           |
| 🔴     | aeiou.site                                                          | 🇨🇦   |              |
| 🔴     | aenigma.xyz                                                         | 🇫🇷   |              |
| 🟢     | aeternum.cz                                                         | 🇨🇿   | ✅           |
| 🟢     | afcprima.co.id                                                      | 🇮🇩   | ✅           |
| 🟢     | agayon.be                                                           | 🇩🇪   | 🔒           |
| ❌     | ~~agol.one~~                                                        | ❓   |              |
| 🟢     | ahtna.org                                                           | 🇪🇸   | 🔒           |
| 🔴     | aicode.icu                                                          | 🇺🇸   |              |
| 🔴     | airastana.com                                                       | 🇬🇧   |              |
| 🔴     | airhorn.de                                                          | 🇩🇪   |              |
| 🟢     | albertmedia.com                                                     | 🇩🇪   | 🔒           |
| 🟢     | aldentesoftware.dk                                                  | 🇩🇰   | ✅           |
| ❌     | ~~alertamxdev.net~~                                                 | ❓   |              |
| 🟢     | alesur.nl                                                           | 🇳🇱   | ✅           |
| 🟢     | alexm51.net                                                         | 🇷🇺   | 🔒           |
| ❌     | ~~allesweg.wtf~~                                                    | ❓   |              |
| 🔴     | almirall.com                                                        | 🇳🇱   |              |
| 🟢     | alongtheedge.net                                                    | 🇩🇪   | 🔒           |
| 🔴     | alpha-labs.net                                                      | 🇩🇪   |              |
| ❌     | ~~alpha.konfident.me~~                                              | ❓   |              |
| 🟡     | alpha.push.monal-im.org                                             | 🇩🇪   |              |
| ❌     | ~~alphajabber.de~~                                                  | ❓   |              |
| 🟢     | alterednarrative.net                                                | 🇬🇧   | 🔒           |
| ❌     | ~~alternanet.fr~~                                                   | ❓   |              |
| 🟢     | altimos.de                                                          | 🇩🇪   | 🔒           |
| 🔴     | altlinux.org                                                        | 🇷🇺   |              |
| 🔴     | amadeus.com                                                         | 🇺🇸   |              |
| 🔴     | amdocs.com                                                          | 🇬🇧   |              |
| 🟢     | amette.eu                                                           | 🇩🇪   | 🔒           |
| 🔴     | amhost.net                                                          | 🇳🇱   |              |
| ❌     | ~~amoladro.ga~~                                                     | ❓   |              |
| 🔴     | ams-one.bestlineuc.com                                              | 🇺🇸   |              |
| 🔴     | ams-two.bestlineuc.com                                              | 🇺🇸   |              |
| 🟢     | ams.vtrnegocios.com                                                 | ❓   | 🔒           |
| 🟢     | amshn.cbscloudvoice.com                                             | ❓   | 🔒           |
| 🟢     | amyanddavid.net                                                     | 🇺🇸   | 🔒           |
| 🔴     | an-netz.de                                                          | 🇩🇪   |              |
| ❌     | ~~anarc.host~~                                                      | ❓   |              |
| ❌     | ~~anarcode.berlin~~                                                 | ❓   |              |
| 🔴     | anche.no                                                            | ❓   |              |
| 🔴     | andreasschulze.de                                                   | 🇩🇪   |              |
| 🟢     | animalnet.de                                                        | 🇩🇪   | 🔒           |
| 🔴     | annih.de                                                            | 🇩🇪   |              |
| 🟢     | anon.jabberfr.org                                                   | 🇫🇷   | 🔒           |
| 🔴     | anoncloud.link                                                      | 🇨🇦   |              |
| 🟢     | anonym.im                                                           | 🇩🇪   | ✅           |
| 🟢     | anonymitaet-im-inter.net                                            | 🇩🇪   | 🔒           |
| 🟢     | anoxinon.me                                                         | 🇩🇪   | ✅           |
| ❌     | ~~anrc.mooo.com~~                                                   | ❓   |              |
| ❌     | ~~antilockdown.org~~                                                | ❓   |              |
| 🟢     | antipoul.fr                                                         | 🇫🇷   | ✅           |
| 🔴     | apdu.fr                                                             | 🇫🇷   |              |
| 🟢     | api.coredial.com                                                    | 🇺🇸   | 🔒           |
| 🟢     | api00000001.xfinityhome.com                                         | 🇺🇸   | ✅           |
| 🟢     | apirie.uk                                                           | 🇩🇪   | 🔒           |
| 🟢     | app.suitabletech.com                                                | 🇺🇸   | 🔒           |
| 🟢     | apps.orimos.dev                                                     | 🇩🇪   | 🔒           |
| ❌     | ~~apvc.uk~~                                                         | ❓   |              |
| 🟢     | aquilatech.com                                                      | 🇺🇸   | ✅           |
| ❌     | ~~ar78.ru~~                                                         | ❓   |              |
| 🔴     | arch-linux.cz                                                       | 🇩🇪   |              |
| ❌     | ~~arcipelago.ml~~                                                   | ❓   |              |
| 🟢     | area49.net                                                          | 🇺🇸   | 🔒           |
| 🟢     | ari.lt                                                              | 🇩🇪   | ✅           |
| 🟢     | ark.lu                                                              | 🇫🇷   | 🔒           |
| 🟢     | asnelt.org                                                          | 🇬🇧   | 🔒           |
| 🟢     | asozial.org                                                         | 🇩🇪   | ✅           |
| 🟢     | aswjab.com                                                          | 🇸🇬   | ✅           |
| 🟢     | asxp.io                                                             | 🇫🇮   | ✅           |
| 🔴     | atdot.eu                                                            | 🇫🇷   |              |
| 🔴     | auri.illmeyer.com                                                   | 🇩🇪   |              |
| 🔴     | auth.meet.corrently.cloud                                           | 🇩🇪   |              |
| ❌     | ~~autistiche.org~~                                                  | ❓   |              |
| ❌     | ~~autistici.org~~                                                   | ❓   |              |
| 🟢     | average.org                                                         | 🇩🇪   | 🔒           |
| 🟢     | avia.cab                                                            | 🇫🇮   | 🔒           |
| 🔴     | awccasan.chat                                                       | 🇦🇫   |              |
| 🔴     | ayena.de                                                            | 🇫🇮   |              |
| 🟢     | azha.de                                                             | 🇩🇪   | 🔒           |
| ❌     | ~~b0x.me~~                                                          | ❓   |              |
| ❌     | ~~b133a6e.online-server.cloud~~                                     | ❓   |              |
| 🟢     | babai.ru                                                            | 🇷🇺   | 🔒           |
| 🔴     | babbelbu.de                                                         | 🇩🇪   |              |
| ❌     | ~~babbleto.me~~                                                     | ❓   |              |
| ❌     | ~~bacon-burger.ddns.net~~                                           | ❓   |              |
| 🟢     | badarg.com                                                          | 🇺🇸   | ✅           |
| 🟢     | badc0de.net                                                         | 🇳🇱   | 🔒           |
| 🟢     | baissade.eu                                                         | 🇫🇷   | 🔒           |
| 🔴     | bakka.su                                                            | 🇨🇦   |              |
| 🔴     | balaskas.gr                                                         | 🇩🇪   |              |
| 🟢     | ban.herbesfolles.org                                                | 🇫🇷   | 🔒           |
| 🟢     | bana.casa                                                           | 🇨🇭   | ✅           |
| 🟢     | bananach.space                                                      | 🇩🇪   | 🔒           |
| 🟢     | bandrate.org                                                        | 🇫🇮   | 🔒           |
| 🟢     | bangpath.net                                                        | 🇩🇪   | ✅           |
| 🟢     | banliq.fr                                                           | 🇫🇷   | ✅           |
| 🟢     | based.pt                                                            | 🇵🇹   | ✅           |
| ❌     | ~~bastardi.net~~                                                    | ❓   |              |
| 🟢     | bastelbude.eu                                                       | 🇩🇪   | ✅           |
| 🟢     | batista.in                                                          | 🇧🇷   | 🔒           |
| 🟢     | baufinanzierungspool.crown.de                                       | 🇩🇪   | 🔒           |
| 🟢     | be3.ovh                                                             | 🇩🇪   | ✅           |
| 🟢     | beherit.pl                                                          | 🇵🇱   | ✅           |
| 🟢     | beitter.de                                                          | 🇩🇪   | ✅           |
| ❌     | ~~bells23.org.uk~~                                                  | ❓   |              |
| 🟢     | bent.io                                                             | 🇺🇸   | ✅           |
| 🟢     | best.net.pl                                                         | 🇫🇷   | 🔒           |
| ❌     | ~~bestgirl.cf~~                                                     | ❓   |              |
| 🟢     | bestoph.de                                                          | 🇩🇪   | 🔒           |
| 🔴     | beta.kontalk.net                                                    | 🇬🇧   |              |
| 🔴     | bezpalko.com                                                        | 🇫🇷   |              |
| 🟢     | bhfive.com                                                          | 🇺🇸   | ✅           |
| 🔴     | bhtooefr.org                                                        | 🇺🇸   |              |
| 🟢     | biboumail.fr                                                        | 🇨🇦   | ✅           |
| ❌     | ~~biden.lgbt~~                                                      | ❓   |              |
| 🟢     | bignet.bid                                                          | 🇷🇴   | ✅           |
| 🔴     | bildco.ca                                                           | 🇨🇦   |              |
| 🟡     | bing-bong.de                                                        | 🇩🇪   |              |
| 🟢     | bingo-ev.de                                                         | 🇩🇪   | 🔒           |
| 🟢     | biohazardous.de                                                     | 🇩🇪   | 🔒           |
| 🟢     | bitbix.com                                                          | 🇩🇪   | 🔒           |
| 🟢     | bitch.dance                                                         | 🇳🇱   | 🔒           |
| 🟢     | bitcheese.net                                                       | 🇷🇴   | ✅           |
| ❌     | ~~bitgam.im~~                                                       | ❓   |              |
| 🟢     | bitpipeline.org                                                     | 🇳🇱   | 🔒           |
| 🟢     | bitquell.de                                                         | 🇩🇪   | ✅           |
| 🟢     | bjoernb.org                                                         | 🇩🇪   | 🔒           |
| 🟢     | bka.li                                                              | 🇩🇪   | 🔒           |
| 🟢     | bkleemann.de                                                        | 🇩🇪   | 🔒           |
| 🔴     | bl0rg.net                                                           | 🇩🇪   |              |
| 🟢     | bl4ckb0x.biz                                                        | 🇩🇪   | ✅           |
| 🟢     | bl4ckb0x.de                                                         | 🇩🇪   | ✅           |
| 🟢     | bl4ckb0x.eu                                                         | 🇩🇪   | ✅           |
| 🟢     | bl4ckb0x.info                                                       | 🇩🇪   | ✅           |
| 🟢     | bl4ckb0x.org                                                        | 🇩🇪   | ✅           |
| 🔴     | blabber.im                                                          | 🇩🇪   |              |
| ❌     | ~~blabberbase.eu~~                                                  | ❓   |              |
| 🟢     | blabla.berlin                                                       | 🇩🇪   | 🔒           |
| 🟢     | blabla.itopie.ch                                                    | 🇨🇭   | 🔒           |
| 🔴     | blackjabber.ru                                                      | 🇫🇮   |              |
| 🟢     | blackseo.pro                                                        | 🇳🇱   | ✅           |
| 🔴     | blackteam.org                                                       | 🇨🇦   |              |
| ❌     | ~~blah.im~~                                                         | ❓   |              |
| 🟢     | blesmrt.net                                                         | 🇫🇷   | 🔒           |
| 🟢     | blinkenbunt.org                                                     | 🇩🇪   | ✅           |
| 🟢     | blitzmessage.eu                                                     | 🇩🇪   | ✅           |
| 🟢     | bloat.cat                                                           | 🇩🇪   | 🔒           |
| 🔴     | blob.cat                                                            | 🇨🇭   |              |
| 🟡     | blog.jmp.chat                                                       | 🇨🇦   |              |
| 🟡     | bnw.im                                                              | 🇳🇱   |              |
| 🔴     | bo-tech.de                                                          | 🇩🇪   |              |
| ❌     | ~~bobelifx.pro~~                                                    | ❓   |              |
| 🔴     | bocc.de                                                             | 🇩🇪   |              |
| 🔴     | boez.eu                                                             | 🇫🇷   |              |
| 🔴     | boisen.org                                                          | 🇦🇹   |              |
| 🔴     | bombolenath.site                                                    | 🇩🇪   |              |
| 🟡     | bone.digitalis.org                                                  | 🇩🇪   |              |
| 🔴     | bonito.cafe                                                         | 🇨🇦   |              |
| 🟢     | bonns5te.de                                                         | ❓   | ✅           |
| 🟢     | bookcargo.in                                                        | 🇸🇬   | 🔒           |
| 🟢     | booq.org                                                            | 🇩🇪   | ✅           |
| ❌     | ~~borked.science~~                                                  | ❓   |              |
| ⏳     | boudoir.name                                                        | 🇫🇷   |              |
| 🟡     | braves.com                                                          | 🇺🇸   |              |
| 🟢     | breach.im                                                           | 🇩🇪   | ✅           |
| 🟢     | breached.im                                                         | 🇩🇪   | ✅           |
| 🔴     | breakvolt.com                                                       | 🇺🇸   |              |
| 🟢     | brie.tech                                                           | 🇨🇦   | ✅           |
| 🟡     | brunofontes.net                                                     | 🇩🇪   |              |
| 🟢     | bsd.moe                                                             | 🇺🇸   | 🔒           |
| 🟢     | buchert.pl                                                          | 🇫🇷   | ✅           |
| 🟢     | budaev.info                                                         | 🇬🇧   | ✅           |
| 🔴     | buddyverse.one                                                      | 🇺🇸   |              |
| 🟢     | burtrum.me                                                          | 🇺🇸   | 🔒           |
| ⏳     | busyboredom.com                                                     | 🇨🇦   |              |
| ❌     | ~~buta.moe~~                                                        | ❓   |              |
| 🟢     | bvnf.space                                                          | 🇩🇪   | ✅           |
| 🔴     | byof.duckdns.org                                                    | 🇺🇸   |              |
| 🟢     | bytewerk.org                                                        | 🇩🇪   | 🔒           |
| 🟢     | c-schmidt.eu                                                        | 🇩🇪   | 🔒           |
| 🟢     | c0nnect.de                                                          | 🇩🇪   | ✅           |
| 🔴     | c3.whatsapp.net                                                     | 🇨🇦   |              |
| 🟢     | c99x.cc                                                             | 🇩🇪   | ✅           |
| 🟢     | c99x.io                                                             | 🇩🇪   | ✅           |
| 🟢     | ca.libraryh3lp.com                                                  | 🇨🇦   | ✅           |
| 🟢     | caliban.org                                                         | 🇩🇪   | 🔒           |
| 🟢     | camelia.dev                                                         | 🇫🇮   | 🔒           |
| 🟢     | canadatux.org                                                       | 🇩🇪   | ✅           |
| 🟢     | canary.city                                                         | 🇺🇸   | ✅           |
| 🟢     | canchat.org                                                         | 🇺🇸   | ✅           |
| ❌     | ~~canvon.de~~                                                       | ❓   |              |
| 🟢     | carnetnoir.fr                                                       | 🇫🇷   | ✅           |
| 🟢     | casablanca.cz                                                       | 🇨🇿   | 🔒           |
| 🟢     | cascarilla.social                                                   | 🇫🇷   | 🔒           |
| 🔴     | caser.es                                                            | 🇬🇧   |              |
| 🟢     | cashgroup.me                                                        | 🇩🇪   | ✅           |
| ❌     | ~~casp3r.net~~                                                      | ❓   |              |
| 🟢     | catmail.de                                                          | 🇩🇪   | 🔒           |
| 🟢     | catto.garden                                                        | 🇩🇪   | ✅           |
| 🔴     | catwithaclari.net                                                   | 🇺🇸   |              |
| 🟢     | centerbikhoir.com                                                   | 🇸🇬   | 🔒           |
| 🔴     | cepheide.org                                                        | 🇩🇪   |              |
| 🟢     | cfbw.eu                                                             | 🇩🇪   | ✅           |
| 🟢     | chadok.info                                                         | 🇫🇷   | 🔒           |
| 🟢     | chalec.org                                                          | 🇫🇷   | ✅           |
| 🟢     | chamley.eu                                                          | 🇳🇱   | 🔒           |
| 🟢     | chaosdorf.de                                                        | 🇩🇪   | ✅           |
| 🟢     | chaossource.net                                                     | 🇫🇷   | 🔒           |
| 🔴     | chapril.org                                                         | 🇩🇪   |              |
| 🟢     | chat-production.findaplayer.com                                     | 🇺🇸   | 🔒           |
| 🟢     | chat.1998.social                                                    | 🇺🇸   | ✅           |
| 🟢     | chat.1pcom.net                                                      | 🇺🇸   | 🔒           |
| 🟡     | chat.404.city                                                       | 🇦🇹   |              |
| ❌     | ~~chat.accessbhsystems.com~~                                        | ❓   |              |
| ❌     | ~~chat.aceno.de~~                                                   | ❓   |              |
| 🟢     | chat.affinityiq.net.au                                              | 🇦🇺   | 🔒           |
| 🔴     | chat.americaswebradio.com                                           | 🇨🇦   |              |
| 🟢     | chat.antoineve.me                                                   | 🇫🇷   | 🔒           |
| 🔴     | chat.aplika.me                                                      | ❓   |              |
| ❌     | ~~chat.arles.cloud~~                                                | ❓   |              |
| 🟢     | chat.ascend.de                                                      | 🇩🇪   | ✅           |
| 🔴     | chat.athemis.de                                                     | 🇩🇪   |              |
| ❌     | ~~chat.authenyo.xyz~~                                               | ❓   |              |
| 🔴     | chat.bestpicsofrichardgrieco.com                                    | 🇺🇸   |              |
| 🟢     | chat.between-us.online                                              | 🇺🇸   | ✅           |
| 🟡     | chat.bitlab21.com                                                   | 🇩🇪   |              |
| 🟢     | chat.borgcube.xyz                                                   | 🇫🇮   | ✅           |
| 🟡     | chat.c3d2.de                                                        | 🇩🇪   |              |
| 🔴     | chat.cdn.whatsapp.net                                               | 🇩🇪   |              |
| 🟢     | chat.ceskar.xyz                                                     | 🇨🇿   | 🔒           |
| ❌     | ~~chat.chaouane.xyz~~                                               | ❓   |              |
| 🔴     | chat.chrisbeckstrom.com                                             | 🇨🇦   |              |
| 🔴     | chat.cloud.nextplatform.ai                                          | 🇮🇩   |              |
| 🟡     | chat.cluxia.eu                                                      | 🇩🇪   |              |
| ❌     | ~~chat.cohtitan.com~~                                               | ❓   |              |
| 🟡     | chat.coolcatz.club                                                  | 🇩🇪   |              |
| ❌     | ~~chat.crimsh.com~~                                                 | ❓   |              |
| 🔴     | chat.daemonplus.com                                                 | 🇯🇵   |              |
| 🟡     | chat.debianforum.de                                                 | 🇩🇪   |              |
| 🟢     | chat.deqc.xyz                                                       | 🇮🇪   | ✅           |
| 🔴     | chat.doozan.com                                                     | 🇺🇸   |              |
| ❌     | ~~chat.dorochat.net~~                                               | ❓   |              |
| ❌     | ~~chat.dtwresearch.com~~                                            | ❓   |              |
| ❌     | ~~chat.e264.co.uk~~                                                 | ❓   |              |
| ❌     | ~~chat.e2ee.li~~                                                    | ❓   |              |
| 🟢     | chat.eegz.cc                                                        | 🇺🇸   | ✅           |
| ❌     | ~~chat.ejercito.mil.ec~~                                            | ❓   |              |
| ❌     | ~~chat.engarda.org~~                                                | ❓   |              |
| 🟢     | chat.evenbalance.com                                                | 🇺🇸   | ✅           |
| ❌     | ~~chat.fedi.life~~                                                  | ❓   |              |
| 🟡     | chat.fi.muni.cz                                                     | 🇨🇿   |              |
| 🟢     | chat.fossch.at                                                      | 🇩🇪   | ✅           |
| ❌     | ~~chat.fosszone.org~~                                               | ❓   |              |
| 🟢     | chat.fountainpen.it                                                 | 🇩🇪   | 🔒           |
| 🟢     | chat.fr8.app                                                        | 🇺🇸   | ✅           |
| 🟡     | chat.gayfr.social                                                   | 🇫🇷   |              |
| ❌     | ~~chat.genular.com~~                                                | ❓   |              |
| 🟢     | chat.her.st                                                         | 🇩🇪   | ✅           |
| ❌     | ~~chat.humboldt-institut.org~~                                      | ❓   |              |
| 🟢     | chat.intevation.de                                                  | 🇩🇪   | ✅           |
| 🟡     | chat.jabb.im                                                        | 🇨🇿   |              |
| ❌     | ~~chat.jmessanger.ml~~                                              | ❓   |              |
| 🔴     | chat.jooysmedia.com                                                 | 🇺🇸   |              |
| ❌     | ~~chat.kaiseapp.in~~                                                | ❓   |              |
| 🟡     | chat.kapdesk.com                                                    | 🇸🇬   |              |
| 🔴     | chat.lgts.xyz                                                       | 🇯🇵   |              |
| 🔴     | chat.linux-burg.de                                                  | 🇩🇪   |              |
| 🔴     | chat.ljtransportation.co.uk                                         | 🇬🇧   |              |
| ❌     | ~~chat.mass-trespass.uk~~                                           | ❓   |              |
| 🟢     | chat.moca-kinder.de                                                 | 🇩🇪   | ✅           |
| ❌     | ~~chat.myecloud.org~~                                               | ❓   |              |
| 🟢     | chat.nnto.net                                                       | 🇯🇵   | ✅           |
| 🟢     | chat.nosarcun.net                                                   | 🇨🇭   | 🔒           |
| ❌     | ~~chat.oakhillcog.info~~                                            | ❓   |              |
| 🔴     | chat.pegelinux.top                                                  | 🇩🇪   |              |
| 🟢     | chat.qdnx.org                                                       | 🇺🇸   | ✅           |
| 🟢     | chat.quickblox.com                                                  | 🇺🇸   | 🔒           |
| 🟡     | chat.qwik.space                                                     | 🇸🇪   |              |
| 🔴     | chat.radioactive-unicorn.de                                         | 🇩🇪   |              |
| 🟢     | chat.rattakete.de                                                   | 🇩🇪   | ✅           |
| ❌     | ~~chat.rcyf.club~~                                                  | ❓   |              |
| ❌     | ~~chat.retiolus.net~~                                               | ❓   |              |
| 🔴     | chat.rhun.co.nz                                                     | 🇳🇿   |              |
| 🟡     | chat.rvb.name                                                       | 🇷🇺   |              |
| 🔴     | chat.salon                                                          | 🇺🇸   |              |
| 🟢     | chat.santanas.co.za                                                 | 🇿🇦   | ✅           |
| ❌     | ~~chat.savali.me~~                                                  | ❓   |              |
| 🔴     | chat.sciotto.it                                                     | 🇬🇧   |              |
| ❌     | ~~chat.seb78.com~~                                                  | ❓   |              |
| 🟡     | chat.sfconservancy.org                                              | 🇨🇦   |              |
| ❌     | ~~chat.shm.productions~~                                            | ❓   |              |
| 🟢     | chat.silverchat.xyz                                                 | 🇺🇸   | ✅           |
| 🔴     | chat.simplify360.com                                                | 🇺🇸   |              |
| 🟢     | chat.sirtf.com                                                      | 🇺🇸   | 🔒           |
| 🔴     | chat.sitall.com                                                     | 🇷🇺   |              |
| 🔴     | chat.sitenear.com                                                   | ❓   |              |
| 🟢     | chat.skyshanty.xyz                                                  | 🇺🇸   | ✅           |
| 🟢     | chat.smithtodon.org                                                 | 🇺🇸   | ✅           |
| ❌     | ~~chat.solvality.com~~                                              | ❓   |              |
| 🔴     | chat.speckmarschall.de                                              | 🇫🇷   |              |
| ❌     | ~~chat.sum7.eu~~                                                    | ❓   |              |
| ❌     | ~~chat.tiuxo.com~~                                                  | ❓   |              |
| 🟢     | chat.toel.it                                                        | 🇫🇷   | 🔒           |
| ❌     | ~~chat.topografus.ro~~                                              | ❓   |              |
| 🟢     | chat.tripleback.net                                                 | 🇺🇸   | 🔒           |
| 🟢     | chat.trueelena.org                                                  | 🇩🇪   | ✅           |
| 🟢     | chat.ttstudio-services.de                                           | 🇩🇪   | ✅           |
| ❌     | ~~chat.unicornuniverse.eu~~                                         | ❓   |              |
| 🔴     | chat.wiva.com                                                       | 🇺🇸   |              |
| 🟢     | chat.xmpp.uy                                                        | 🇺🇾   | ✅           |
| 🔴     | chat.youdabomb.social                                               | 🇫🇷   |              |
| ❌     | ~~chat.zapto.org~~                                                  | ❓   |              |
| ❌     | ~~chat.zcyph.cc~~                                                   | ❓   |              |
| ❌     | ~~chat.zesfca.com~~                                                 | ❓   |              |
| ❌     | ~~chat234.tk~~                                                      | ❓   |              |
| 🟢     | chat4.one                                                           | 🇩🇪   | ✅           |
| 🔴     | chatim.elyments.com                                                 | 🇮🇳   |              |
| 🔴     | chatme.im                                                           | 🇺🇸   |              |
| 🟢     | chatnow.ch                                                          | 🇨🇭   | ✅           |
| ❌     | ~~chatomemo.net~~                                                   | ❓   |              |
| 🟢     | chatrix.one                                                         | 🇨🇭   | ✅           |
| 🟢     | chatrooms.emisocks.com                                              | 🇫🇮   | 🔒           |
| 🟡     | chatrooms.hackerposse.com                                           | 🇺🇸   |              |
| 🔴     | chatrooms.youdabomb.social                                          | 🇫🇷   |              |
| ❌     | ~~chatsecret.net~~                                                  | ❓   |              |
| 🔴     | chatsecret.xyz                                                      | 🇨🇦   |              |
| ❌     | ~~chatsecure.su~~                                                   | ❓   |              |
| 🔴     | chatserver.dil.in                                                   | 🇮🇳   |              |
| ❌     | ~~chatserver.space~~                                                | ❓   |              |
| 🔴     | chatserver.xgen.in                                                  | 🇮🇳   |              |
| 🟢     | chatterboxtown.us                                                   | 🇺🇸   | ✅           |
| 🔴     | chdft.net                                                           | 🇩🇪   |              |
| 🔴     | cheatstreamers.com                                                  | 🇵🇱   |              |
| 🟡     | cheogram.com                                                        | 🇨🇦   |              |
| 🔴     | chfrank.net                                                         | 🇩🇪   |              |
| 🟢     | chibi-nah.net                                                       | 🇫🇷   | 🔒           |
| 🟢     | chicago.vc                                                          | 🇺🇸   | 🔒           |
| 🟢     | chill.to                                                            | 🇩🇪   | 🔒           |
| 🟢     | chinwag.im                                                          | 🇦🇺   | ✅           |
| 🟢     | christiansaga.de                                                    | 🇩🇪   | 🔒           |
| 🟢     | chronowerks.de                                                      | 🇩🇪   | 🔒           |
| 🟢     | chtisurel.net                                                       | 🇨🇦   | ✅           |
| 🟢     | ciernik.sk                                                          | 🇸🇰   | ✅           |
| 🔴     | cigliola.com                                                        | 🇮🇹   |              |
| ❌     | ~~citw.lgbt~~                                                       | ❓   |              |
| ❌     | ~~cloud.fosszone.org~~                                              | ❓   |              |
| 🟡     | cloud.nosarcun.net                                                  | 🇨🇭   |              |
| 🟡     | cloudfiles.at                                                       | 🇩🇪   |              |
| ❌     | ~~cluster-c.club~~                                                  | ❓   |              |
| ❌     | ~~cluster.sx~~                                                      | ❓   |              |
| 🟢     | cluxia.eu                                                           | 🇩🇪   | 🔒           |
| 🟢     | cock.li                                                             | 🇷🇴   | 🔒           |
| 🟢     | cocker.cc                                                           | 🇩🇪   | 🔒           |
| 🟢     | codepainters.com                                                    | 🇩🇪   | 🔒           |
| 🟢     | codinggain.com                                                      | 🇬🇧   | 🔒           |
| 🔴     | codingteam.net                                                      | 🇨🇦   |              |
| 🟢     | coffee-coder.com                                                    | 🇩🇪   | 🔒           |
| 🔴     | cofob.ru                                                            | 🇨🇦   |              |
| 🟢     | coldfeet.de                                                         | 🇩🇪   | 🔒           |
| 🔴     | coldwareveryday.com                                                 | 🇩🇪   |              |
| 🟡     | colincogle.name                                                     | 🇺🇸   |              |
| 🟢     | collapsar.de                                                        | 🇩🇪   | ✅           |
| ❌     | ~~colloquy.ca~~                                                     | ❓   |              |
| 🟢     | comfix.cc                                                           | 🇩🇪   | ✅           |
| 🟡     | comics.movim.eu                                                     | 🇩🇪   |              |
| 🔴     | comm.labristeknoloji.com                                            | 🇨🇦   |              |
| 🟢     | comms.edenist.net                                                   | 🇦🇺   | ✅           |
| ❌     | ~~competenceslinux.com~~                                            | ❓   |              |
| 🟡     | compliance.conversations.im                                         | 🇩🇪   |              |
| 🟢     | computerfreunde.org                                                 | 🇩🇪   | 🔒           |
| 🟢     | conexizan.de                                                        | 🇩🇪   | 🔒           |
| 🟡     | conf.jabberes.org                                                   | 🇩🇪   |              |
| 🟡     | conf.lilotux.net                                                    | 🇫🇷   |              |
| 🟡     | conference.0-chan.ru                                                | 🇫🇷   |              |
| ❌     | ~~conference.0xbd.space~~                                           | ❓   |              |
| ❌     | ~~conference.1jabber.com~~                                          | ❓   |              |
| 🟡     | conference.ad5ey.net                                                | 🇺🇸   |              |
| 🟡     | conference.anoxinon.me                                              | 🇩🇪   |              |
| 🟡     | conference.bka.li                                                   | 🇩🇪   |              |
| 🟡     | conference.c3l.lu                                                   | 🇷🇴   |              |
| 🟡     | conference.chaostreffbern.ch                                        | 🇨🇭   |              |
| 🟡     | conference.coding4coffee.org                                        | 🇩🇪   |              |
| 🟡     | conference.conversejs.org                                           | 🇩🇪   |              |
| 🟡     | conference.esiliati.org                                             | 🇷🇴   |              |
| 🟡     | conference.everypony.info                                           | ❓   |              |
| 🟡     | conference.gajim.org                                                | 🇫🇷   |              |
| 🟢     | conference.igniterealtime.org                                       | 🇩🇪   | 🔒           |
| 🟡     | conference.jabb3r.org                                               | 🇩🇪   |              |
| 🔴     | conference.jabber-germany.de                                        | 🇩🇪   |              |
| 🟡     | conference.jabber.at                                                | 🇦🇹   |              |
| 🔴     | conference.jabber.chaostreff-osnabrueck.de                          | 🇩🇪   |              |
| 🟡     | conference.jabber.darmstadt.ccc.de                                  | 🇩🇪   |              |
| 🟡     | conference.jabber.drpetervoigt.de                                   | 🇩🇪   |              |
| 🟡     | conference.jabber.fsfe.org                                          | 🇩🇪   |              |
| 🟡     | conference.jabber.org                                               | 🇨🇦   |              |
| 🟡     | conference.jabber.owl-soft.de                                       | 🇩🇪   |              |
| ❌     | ~~conference.jabjab.de~~                                            | ❓   |              |
| 🟡     | conference.jadara.org.uk                                            | 🇫🇮   |              |
| 🟡     | conference.magicbroccoli.de                                         | 🇩🇪   |              |
| 🟡     | conference.mailbox.org                                              | 🇩🇪   |              |
| 🟡     | conference.matrixnode.net                                           | 🇩🇪   |              |
| 🟡     | conference.movim.eu                                                 | 🇩🇪   |              |
| 🟡     | conference.null-pointer.eu                                          | 🇩🇪   |              |
| 🔴     | conference.oss-it.ru                                                | 🇨🇭   |              |
| 🟡     | conference.pidgin.im                                                | 🇺🇸   |              |
| 🟡     | conference.process-one.net                                          | 🇮🇪   |              |
| 🟡     | conference.prosody.im                                               | 🇬🇧   |              |
| ❌     | ~~conference.ruhr-uni-bochum.de~~                                   | ❓   |              |
| 🔴     | conference.sigil.tk                                                 | 🇳🇱   |              |
| 🟡     | conference.spectrum.im                                              | 🇬🇧   |              |
| 🟡     | conference.trashserver.net                                          | 🇩🇪   |              |
| 🟡     | conference.tuxzone.org                                              | 🇩🇪   |              |
| 🟡     | conference.ubuntu-jabber.de                                         | 🇩🇪   |              |
| ❌     | ~~conference.waynet.pl~~                                            | ❓   |              |
| 🟡     | conference.weiss.in-berlin.de                                       | 🇩🇪   |              |
| 🟡     | conference.xmpp.jp                                                  | 🇯🇵   |              |
| 🟡     | conference.zwohundertvier.de                                        | 🇩🇪   |              |
| 🟢     | coniuncte.de                                                        | 🇩🇪   | ✅           |
| 🟢     | conrad-kostecki.de                                                  | 🇩🇪   | ✅           |
| 🟢     | constexpr.org                                                       | 🇬🇧   | 🔒           |
| ❌     | ~~contextual.monster~~                                              | ❓   |              |
| 🔴     | convergent.cc                                                       | 🇫🇷   |              |
| 🟢     | conversations.im                                                    | 🇩🇪   | ✅           |
| ❌     | ~~convi.goip.de~~                                                   | ❓   |              |
| 🟢     | cookie-factory.de                                                   | 🇦🇹   | 🔒           |
| 🟢     | cookiechat.de                                                       | 🇩🇪   | 🔒           |
| 🟢     | coolcatz.club                                                       | 🇩🇪   | 🔒           |
| 🟢     | cosarara.me                                                         | 🇩🇪   | ✅           |
| 🟢     | crackbaby.de                                                        | 🇩🇪   | 🔒           |
| 🟢     | crdmendoza.net                                                      | 🇨🇦   | 🔒           |
| 🟢     | creep.im                                                            | 🇷🇺   | ✅           |
| 🔴     | crimsh.com                                                          | 🇨🇦   |              |
| 🟢     | crokk.eu                                                            | 🇩🇪   | ✅           |
| ❌     | ~~crpt.in~~                                                         | ❓   |              |
| 🟢     | crxb.cc                                                             | 🇨🇦   | ✅           |
| 🟢     | crypt.lol                                                           | 🇫🇷   | 🔒           |
| ❌     | ~~cryptnet.ch~~                                                     | ❓   |              |
| ❌     | ~~crypto.cat~~                                                      | ❓   |              |
| ❌     | ~~cryptolab.net~~                                                   | ❓   |              |
| ❌     | ~~cthey.de~~                                                        | ❓   |              |
| 🟢     | cubieserver.de                                                      | 🇨🇭   | ✅           |
| 🟢     | cuspus.com                                                          | 🇬🇧   | ✅           |
| ❌     | ~~cute.science~~                                                    | ❓   |              |
| 🟢     | cweiske.de                                                          | 🇩🇪   | ✅           |
| 🔴     | cyberbabacool.com                                                   | 🇫🇷   |              |
| 🟢     | cybre.city                                                          | 🇫🇮   | 🔒           |
| 🟢     | cybre.ninja                                                         | 🇺🇸   | 🔒           |
| 🔴     | cypher.pw                                                           | 🇨🇦   |              |
| 🔴     | cypherpunk.observer                                                 | 🇩🇪   |              |
| 🟢     | d-a-x.ru                                                            | 🇷🇺   | 🔒           |
| 🟢     | d4m.fr                                                              | 🇫🇷   | ✅           |
| 🟢     | dadosch.de                                                          | 🇩🇪   | 🔒           |
| 🔴     | dalme.net                                                           | 🇫🇷   |              |
| 🔴     | dangr.zone                                                          | 🇩🇪   |              |
| 🟢     | daniels.haus                                                        | 🇫🇷   | ✅           |
| 🟢     | danip.id                                                            | 🇮🇩   | 🔒           |
| 🟢     | danner.de                                                           | 🇩🇪   | 🔒           |
| 🟢     | danwin1210.de                                                       | 🇩🇪   | 🔒           |
| 🟢     | darac.org.uk                                                        | 🇬🇧   | ✅           |
| ❌     | ~~darkchat.space~~                                                  | ❓   |              |
| 🟢     | darkn.space                                                         | 🇱🇹   | ✅           |
| 🔴     | darkness.su                                                         | 🇳🇱   |              |
| 🔴     | darknet.im                                                          | 🇩🇪   |              |
| 🟢     | darknet.nz                                                          | 🇩🇪   | ✅           |
| 🟢     | darkosphere.fr                                                      | 🇫🇷   | 🔒           |
| 🟢     | darlow.co.uk                                                        | 🇬🇧   | 🔒           |
| 🟢     | datasmanthey.de                                                     | 🇫🇷   | 🔒           |
| 🔴     | datavail.com                                                        | 🇺🇸   |              |
| 🟢     | datenkeks.de                                                        | 🇩🇪   | 🔒           |
| 🔴     | datenknoten.me                                                      | 🇩🇪   |              |
| 🟢     | datenwanderung.de                                                   | 🇩🇪   | 🔒           |
| 🔴     | dazboga.in                                                          | 🇨🇿   |              |
| 🟢     | db3ydh.de                                                           | 🇩🇪   | ✅           |
| 🟢     | dcuba.ar                                                            | 🇮🇸   | ✅           |
| ❌     | ~~dcyph.de~~                                                        | ❓   |              |
| 🟢     | ddrs.de                                                             | 🇩🇪   | ✅           |
| 🟢     | ddt-consult.de                                                      | 🇩🇪   | 🔒           |
| ⏳     | debalance.de                                                        | 🇫🇷   |              |
| 🟢     | debianforum.de                                                      | 🇩🇪   | 🔒           |
| 🟢     | decent.im                                                           | 🇬🇧   | ✅           |
| 🔴     | ded.haus                                                            | 🇺🇸   |              |
| 🟢     | deepspace.dedyn.io                                                  | 🇩🇪   | 🔒           |
| 🟢     | deimos.hackerheaven.org                                             | 🇳🇱   | 🔒           |
| 🔴     | deko.cloud                                                          | 🇩🇪   |              |
| 🟢     | delayed.space                                                       | 🇮🇹   | ✅           |
| 🔴     | delirus.biz                                                         | 🇩🇪   |              |
| 🟢     | denshi.org                                                          | 🇱🇺   | ✅           |
| 🟢     | depar.is                                                            | 🇩🇪   | ✅           |
| 🟢     | der-he.de                                                           | 🇩🇪   | 🔒           |
| 🟢     | derhil.de                                                           | 🇩🇪   | 🔒           |
| 🟢     | derjuli.us                                                          | 🇩🇪   | 🔒           |
| 🟢     | deshalbfrei.org                                                     | 🇩🇪   | ✅           |
| 🔴     | dev.dxmpp.com                                                       | 🇺🇸   |              |
| 🟢     | dev001.net                                                          | 🇩🇪   | 🔒           |
| 🔴     | devfs.xyz                                                           | 🇺🇸   |              |
| 🟡     | devpts.de                                                           | 🇩🇪   |              |
| 🟢     | devs.ru                                                             | 🇷🇺   | 🔒           |
| 🟢     | devsn.se                                                            | 🇳🇱   | 🔒           |
| ❌     | ~~df118.im~~                                                        | ❓   |              |
| 🟢     | dhub.im                                                             | 🇩🇪   | ✅           |
| 🟢     | diasp.in                                                            | 🇫🇮   | ✅           |
| ❌     | ~~diaspora.com.ar~~                                                 | ❓   |              |
| 🟢     | dibom.de                                                            | 🇩🇪   | ✅           |
| ⏳     | diebesban.de                                                        | 🇩🇪   |              |
| ❌     | ~~dieg.io~~                                                         | ❓   |              |
| 🟢     | dieklaut.de                                                         | 🇩🇪   | 🔒           |
| 🟢     | dienste.srvdg.de                                                    | 🇩🇪   | 🔒           |
| 🟡     | digdeeper.club                                                      | 🇮🇳   |              |
| 🟢     | digiflazz.net                                                       | 🇸🇬   | 🔒           |
| 🟢     | digitalis.org                                                       | 🇩🇪   | 🔒           |
| 🟢     | dino.im                                                             | 🇩🇪   | ✅           |
| 🟡     | dion.org.ua                                                         | 🇩🇪   |              |
| 🟢     | disasm.info                                                         | 🇫🇮   | 🔒           |
| 🟡     | discloud.eu                                                         | 🇳🇱   |              |
| 🟢     | diskut.eu                                                           | 🇫🇷   | ✅           |
| 🟢     | dismail.de                                                          | 🇩🇪   | ✅           |
| 🟢     | disposed.de                                                         | 🇩🇪   | 🔒           |
| ❌     | ~~disputas.p4g.club~~                                               | ❓   |              |
| 🟢     | disroot.org                                                         | 🇳🇱   | 🔒           |
| ❌     | ~~distruzione.org~~                                                 | ❓   |              |
| 🟢     | dmytrish.net                                                        | 🇩🇪   | 🔒           |
| 🟢     | dmz.rs                                                              | 🇷🇸   | ✅           |
| ❌     | ~~dnaxmpp.danwood.co.uk~~                                           | ❓   |              |
| 🟢     | do-im.de                                                            | 🇩🇪   | ✅           |
| 🟡     | doczkal.eu                                                          | 🇩🇪   |              |
| 🔴     | domob.eu                                                            | 🇫🇷   |              |
| 🟢     | domov.de                                                            | 🇩🇪   | 🔒           |
| 🔴     | dorfbrunnen.eu                                                      | 🇩🇪   |              |
| 🟢     | dosoftware.nl                                                       | 🇳🇱   | 🔒           |
| 🟢     | dosowisko.net                                                       | 🇩🇪   | ✅           |
| 🟢     | dpc.re                                                              | 🇩🇪   | 🔒           |
| 🔴     | dragonsayen.com                                                     | 🇫🇷   |              |
| 🟢     | draugr.de                                                           | 🇩🇪   | ✅           |
| ❌     | ~~dron.city~~                                                       | ❓   |              |
| 🔴     | drossos.de                                                          | 🇩🇪   |              |
| 🔴     | duck.cafe                                                           | 🇫🇮   |              |
| 🟢     | dulo.rocks                                                          | 🇷🇺   | 🔒           |
| ❌     | ~~duochat.eu~~                                                      | ❓   |              |
| 🟡     | durare.org                                                          | 🇫🇮   | 🌐           |
| 🟢     | dw.live                                                             | 🇳🇱   | ✅           |
| 🟢     | dwservice.net                                                       | 🇩🇪   | 🔒           |
| 🟢     | dylex.net                                                           | 🇺🇸   | 🔒           |
| ❌     | ~~dysfin.is~~                                                       | ❓   |              |
| ❌     | ~~dysfinis.net~~                                                    | ❓   |              |
| 🔴     | e-note.com                                                          | 🇨🇦   |              |
| 🟢     | e1mo.de                                                             | 🇫🇷   | ✅           |
| 🔴     | e2e.best                                                            | 🇯🇵   |              |
| 🔴     | e2e.ee                                                              | 🇪🇪   |              |
| 🔴     | e2e.wtf                                                             | 🇺🇸   |              |
| ❌     | ~~earbash.me~~                                                      | ❓   |              |
| 🟡     | eaststudios.jabber.se                                               | 🇳🇱   |              |
| 🔴     | ebalaskas.gr                                                        | 🇬🇷   |              |
| ❌     | ~~ebalo.online~~                                                    | ❓   |              |
| 🟢     | ebene6.org                                                          | 🇩🇪   | 🔒           |
| 🔴     | ec.slickriver.net                                                   | 🇺🇸   |              |
| 🟢     | eckmul.net                                                          | 🇫🇷   | 🔒           |
| ❌     | ~~ee.e2e.ee~~                                                       | ❓   |              |
| ❌     | ~~eee2eee.site~~                                                    | ❓   |              |
| 🟢     | efficito.com                                                        | 🇩🇪   | 🔒           |
| 🟢     | egelesta.net                                                        | 🇪🇸   | 🔒           |
| 🟢     | egregore.fun                                                        | 🇫🇷   | ✅           |
| 🟢     | eigenlab.org                                                        | 🇱🇻   | 🔒           |
| ❌     | ~~ejabber.whitestein.com~~                                          | ❓   |              |
| 🟡     | ejabberd-xmpp.bookboon.io                                           | 🇳🇱   |              |
| ❌     | ~~ejabberd.oneshotservice.com~~                                     | ❓   |              |
| 🔴     | ejabberd.xpeters.in                                                 | 🇴🇲   |              |
| 🟢     | ejls.fr                                                             | 🇳🇱   | 🔒           |
| 🟢     | ejvozal.com                                                         | 🇺🇦   | ✅           |
| ❌     | ~~ekcloud.in~~                                                      | ❓   |              |
| 🟢     | ekmportalmsg.cloudapp.net                                           | 🇳🇱   | 🔒           |
| 🟢     | elaon.de                                                            | 🇩🇪   | 🔒           |
| 🟢     | elcentral.de                                                        | 🇩🇪   | ✅           |
| 🟢     | electrologic.org                                                    | 🇫🇮   | ✅           |
| 🟢     | elektrine.com                                                       | 🇺🇸   | 🔒           |
| ❌     | ~~elektrine.org~~                                                   | ❓   |              |
| 🟢     | elektronenpumpe.de                                                  | 🇩🇪   | 🔒           |
| 🟡     | eleria.net                                                          | 🇩🇪   |              |
| 🟢     | emaks.net                                                           | 🇫🇮   | 🔒           |
| 🔴     | emblik.studio                                                       | 🇩🇪   |              |
| 🟢     | emdeen.com                                                          | 🇮🇩   | ✅           |
| 🔴     | emevth.no-ip.biz                                                    | ❓   |              |
| 🟡     | empoknor.thalax.net                                                 | 🇨🇿   |              |
| 🟢     | emx.mx                                                              | 🇸🇪   | 🔒           |
| 🟢     | encryp.ch                                                           | 🇫🇮   | ✅           |
| 🟢     | eng1ums.lab.nextiva.im                                              | 🇺🇸   | ✅           |
| 🟢     | enpas.org                                                           | 🇩🇪   | 🔒           |
| 🟢     | enricorossi.org                                                     | 🇩🇪   | ✅           |
| 🟢     | enricozini.org                                                      | 🇱🇺   | 🔒           |
| 🟢     | erasmo.info                                                         | 🇧🇷   | 🔒           |
| 🔴     | erdgeist.org                                                        | 🇩🇪   |              |
| 🟢     | erfordia.net                                                        | 🇩🇪   | ✅           |
| 🟢     | eris.cc                                                             | 🇩🇪   | 🔒           |
| 🟢     | eryukov.net                                                         | 🇨🇿   | ✅           |
| 🟢     | escander.ru                                                         | 🇷🇺   | 🔒           |
| 🟢     | esiliati.org                                                        | 🇦🇹   | 🔒           |
| 🟢     | estaog.info                                                         | 🇩🇪   | 🔒           |
| 🟢     | eth0.by                                                             | 🇩🇪   | 🔒           |
| 🔴     | ethicallogistics.com                                                | 🇺🇸   |              |
| ❌     | ~~euclidean-7.space~~                                               | ❓   |              |
| ❌     | ~~everypizza.im~~                                                   | ❓   |              |
| 🟢     | eviljab.me                                                          | 🇵🇱   | 🔒           |
| 🟢     | ewaku.de                                                            | 🇩🇪   | ✅           |
| 🟢     | exclaimindustries.net                                               | 🇺🇸   | 🔒           |
| 🔴     | exmpp.org                                                           | 🇷🇺   |              |
| 🔴     | exmpp.ru                                                            | 🇷🇺   |              |
| 🟢     | exp-jabber-e.zedat.fu-berlin.de                                     | 🇩🇪   | ✅           |
| ❌     | ~~expe.nba.gov.cy~~                                                 | ❓   |              |
| 🟢     | exportfs.de                                                         | 🇩🇪   | 🔒           |
| 🟢     | ezvan.fr                                                            | 🇮🇪   | 🔒           |
| 🟢     | f-ck.eu                                                             | 🇩🇪   | ✅           |
| 🟢     | f.haeder.net                                                        | 🇫🇷   | 🔒           |
| 🔴     | f.reun.de                                                           | 🇩🇪   |              |
| ❌     | ~~faceless.city~~                                                   | ❓   |              |
| 🟢     | faibatalk.co.ke                                                     | 🇰🇪   | 🔒           |
| 🟢     | fam-biewald.de                                                      | 🇩🇪   | 🔒           |
| 🟢     | fam-goedecke.de                                                     | 🇩🇪   | 🔒           |
| 🟢     | fam01.net                                                           | 🇨🇭   | ✅           |
| 🔴     | famchat.de                                                          | 🇫🇷   |              |
| 🟢     | familie-tux.de                                                      | 🇩🇪   | ✅           |
| 🟢     | familieholme.de                                                     | 🇩🇪   | ✅           |
| 🔴     | famillemathy.fr                                                     | 🇫🇷   |              |
| 🟢     | familleneveu.eu                                                     | 🇫🇷   | ✅           |
| 🟢     | fangfufu.co.uk                                                      | 🇬🇧   | 🔒           |
| 🔴     | fastai.mu                                                           | 🇨🇦   |              |
| 🟢     | faui2k12.de                                                         | 🇩🇪   | 🔒           |
| ❌     | ~~fchannel.org~~                                                    | ❓   |              |
| 🔴     | federated.media                                                     | 🇨🇦   |              |
| ❌     | ~~fedi.club~~                                                       | ❓   |              |
| 🟢     | fediflix.org                                                        | 🇩🇪   | ✅           |
| 🟢     | feministwiki.org                                                    | 🇩🇪   | 🔒           |
| 🟢     | fenchurch.space                                                     | 🇩🇪   | 🔒           |
| 🔴     | fetziverse.de                                                       | 🇩🇪   |              |
| 🟢     | fi.cz                                                               | 🇨🇿   | 🔒           |
| 🔴     | fidei.xyz                                                           | 🇺🇸   |              |
| 🟢     | filefly.im                                                          | 🇺🇸   | ✅           |
| 🟢     | filezilla-project.org                                               | 🇩🇪   | 🔒           |
| 🔴     | finchen.pi-space.com                                                | 🇩🇪   |              |
| 🟢     | finzel.me                                                           | 🇩🇪   | ✅           |
| ❌     | ~~fis-messenger.eu~~                                                | ❓   |              |
| ❌     | ~~fitcyb.com~~                                                      | ❓   |              |
| ❌     | ~~fizz.candy.surf~~                                                 | ❓   |              |
| 🟢     | fkopelke.de                                                         | 🇩🇪   | ✅           |
| 🟢     | fkurz.net                                                           | 🇩🇪   | 🔒           |
| 🟢     | fleshless.org                                                       | 🇷🇺   | ✅           |
| 🔴     | floppy-pii.de                                                       | 🇨🇦   |              |
| 🟢     | floriandechant.tech                                                 | 🇳🇱   | 🔒           |
| 🟢     | flow.su                                                             | 🇮🇹   | 🔒           |
| 🔴     | flummer.net                                                         | 🇩🇪   |              |
| 🟢     | flutterz.de                                                         | 🇩🇪   | 🔒           |
| 🟢     | fmarier.org                                                         | 🇨🇦   | 🔒           |
| 🟢     | fobos.de                                                            | 🇩🇪   | ✅           |
| 🟢     | forcefemm.ing                                                       | 🇩🇪   | ✅           |
| ❌     | ~~forsen-cock.dedyn.io~~                                            | ❓   |              |
| 🔴     | forsen-cock.duckdns.org                                             | 🇺🇦   |              |
| 🟡     | forum.friendi.ca                                                    | 🇩🇪   |              |
| 🔴     | fossdaily.xyz                                                       | 🇨🇦   |              |
| 🟢     | foxyden.eu                                                          | 🇩🇪   | 🔒           |
| 🔴     | fpunktk.de                                                          | 🇩🇪   |              |
| 🟢     | fr.tild3.org                                                        | 🇩🇪   | 🔒           |
| 🟢     | framatalk.org                                                       | 🇩🇪   | 🔒           |
| 🟡     | frankemanuel.de                                                     | 🇩🇪   |              |
| 🔴     | free.de                                                             | 🇩🇪   |              |
| ❌     | ~~freetheworld.today~~                                              | ❓   |              |
| 🔴     | freinetz.ch                                                         | 🇩🇪   |              |
| 🟢     | freya.cat                                                           | 🇺🇸   | ✅           |
| 🟢     | friendshipismagicsquad.com                                          | 🇨🇦   | 🔒           |
| 🔴     | frihet.eu                                                           | 🇫🇷   |              |
| ❌     | ~~fritze.it~~                                                       | ❓   |              |
| 🟢     | froevel.de                                                          | 🇩🇪   | 🔒           |
| 🟢     | frogeater.eu                                                        | 🇫🇷   | ✅           |
| 🟢     | frolov.net                                                          | 🇺🇸   | 🔒           |
| 🟢     | frolova.org                                                         | 🇨🇦   | 🔒           |
| 🟢     | froth.zone                                                          | 🇫🇮   | ✅           |
| 🟢     | fucktheforce.de                                                     | 🇩🇪   | ✅           |
| 🟢     | fujabber.com                                                        | 🇮🇩   | 🔒           |
| 🔴     | funk-koch.de                                                        | 🇩🇪   |              |
| 🔴     | funkturm.im                                                         | 🇩🇪   |              |
| 🔴     | fusselkater.org                                                     | 🇩🇪   |              |
| 🟢     | fuwafuwa.moe                                                        | 🇩🇪   | 🔒           |
| ❌     | ~~fysh.in~~                                                         | ❓   |              |
| 🔴     | g.whatsapp.net                                                      | 🇩🇪   |              |
| 🟢     | gab.tastysins.com                                                   | 🇩🇪   | ✅           |
| ❌     | ~~gabilgathol.bandrate.org~~                                        | ❓   |              |
| 🔴     | gadaj.eu                                                            | 🇵🇱   |              |
| 🟢     | gadimov.de                                                          | 🇩🇪   | ✅           |
| ❌     | ~~gageure.fr~~                                                      | ❓   |              |
| 🟢     | gajsin.name                                                         | 🇩🇪   | ✅           |
| 🟢     | gamingboard.eu                                                      | 🇩🇪   | 🔒           |
| 🔴     | gammel.cloud                                                        | 🇩🇪   |              |
| 🔴     | gavetachan.org                                                      | 🇧🇷   |              |
| 🟢     | gayfr.live                                                          | 🇱🇹   | ✅           |
| 🟢     | gbdj.ru                                                             | 🇷🇺   | 🔒           |
| ❌     | ~~gecko.space~~                                                     | ❓   |              |
| 🟢     | geekify.de                                                          | 🇩🇪   | 🔒           |
| 🟢     | geekplace.eu                                                        | 🇩🇪   | 🔒           |
| 🟢     | geheimschachtel.de                                                  | 🇩🇪   | ✅           |
| 🔴     | gentoo.live                                                         | 🇯🇵   |              |
| 🟢     | genua.fr                                                            | 🇫🇷   | 🔒           |
| ❌     | ~~geocoucou.chat~~                                                  | ❓   |              |
| 🟢     | geocoucou.im                                                        | 🇨🇦   | ✅           |
| 🟢     | geruempelkammer.de                                                  | 🇩🇪   | ✅           |
| 🟢     | gfaclan.de                                                          | 🇩🇪   | ✅           |
| 🟢     | ggwt.eu                                                             | 🇩🇪   | 🔒           |
| ❌     | ~~ghativega.in~~                                                    | ❓   |              |
| 🟢     | ghic.org                                                            | 🇺🇸   | ✅           |
| 🟢     | ghostdub.de                                                         | 🇫🇮   | 🔒           |
| ❌     | ~~ghosted.ws~~                                                      | ❓   |              |
| 🟢     | gibberish.me                                                        | 🇫🇷   | ✅           |
| 🟢     | gibshare.no-ip.org                                                  | 🇩🇪   | 🔒           |
| 🟢     | giebel.it                                                           | 🇩🇪   | 🔒           |
| 🟡     | gjdwebserver.nl                                                     | 🇳🇱   |              |
| 🟢     | gl-como.it                                                          | 🇩🇪   | ✅           |
| 🟢     | globeiter.info                                                      | 🇩🇪   | 🔒           |
| 🔴     | gmail.com                                                           | 🇺🇸   |              |
| 🔴     | gnu.gr                                                              | 🇬🇷   |              |
| 🟢     | gnurandal.com                                                       | 🇫🇷   | 🔒           |
| 🟢     | godfroy.net                                                         | 🇫🇷   | ✅           |
| 🟢     | goffi.org                                                           | 🇳🇱   | ✅           |
| 🔴     | gofuck.biz                                                          | 🇨🇦   |              |
| ❌     | ~~gofuckbiz.com~~                                                   | ❓   |              |
| 🟢     | gollo.at                                                            | 🇩🇪   | 🔒           |
| 🟡     | goose.snikket.chat                                                  | 🇩🇪   |              |
| 🟢     | gorix.xyz                                                           | 🇨🇦   | ✅           |
| 🟢     | gotroot.ca                                                          | 🇨🇦   | 🔒           |
| 🔴     | gottliebtfreitag.de                                                 | 🇩🇪   |              |
| 🟢     | gramelspacher.ch                                                    | 🇨🇭   | ✅           |
| 🟢     | greedy-it.de                                                        | 🇩🇪   | ✅           |
| 🟢     | grips-edv.de                                                        | 🇩🇪   | 🔒           |
| 🟢     | grobox.de                                                           | 🇩🇪   | ✅           |
| ❌     | ~~grrlz.net~~                                                       | ❓   |              |
| 🟢     | gruni.selfhost.eu                                                   | 🇩🇪   | ✅           |
| 🟢     | grupp-web.de                                                        | 🇩🇪   | 🔒           |
| 🟢     | guardianphone.org                                                   | 🇷🇴   | ✅           |
| 🟢     | gugod.fr                                                            | 🇫🇷   | 🔒           |
| 🟢     | gultsch.de                                                          | 🇩🇪   | ✅           |
| 🟢     | gwalton.net                                                         | 🇺🇸   | ✅           |
| 🟢     | gwynfor.de                                                          | 🇩🇪   | 🔒           |
| ❌     | ~~h0st.club~~                                                       | ❓   |              |
| 🟢     | h2.gay                                                              | 🇳🇱   | ✅           |
| 🔴     | habets.dev                                                          | 🇸🇪   |              |
| ❌     | ~~hacari.net~~                                                      | ❓   |              |
| ❌     | ~~hacari.org~~                                                      | ❓   |              |
| 🟢     | hackerposse.com                                                     | 🇺🇸   | 🔒           |
| 🔴     | hackr.org                                                           | 🇨🇦   |              |
| 🟢     | hacktivis.me                                                        | 🇫🇷   | 🔒           |
| 🟢     | hakhr.net                                                           | 🇫🇷   | 🔒           |
| 🔴     | handskemager.xyz                                                    | 🇳🇱   |              |
| ❌     | ~~hardteckno.com~~                                                  | ❓   |              |
| 🟢     | has.a.hefty.wang                                                    | 🇨🇦   | ✅           |
| 🟢     | hasilocke.de                                                        | 🇩🇪   | 🔒           |
| 🔴     | haunterxmpp.duckdns.org                                             | 🇫🇷   |              |
| 🔴     | hauteresolution.net                                                 | 🇫🇷   |              |
| 🟢     | hax.al                                                              | 🇩🇪   | ✅           |
| 🟢     | hboeck.de                                                           | 🇩🇪   | 🔒           |
| 🟢     | hcoop.net                                                           | 🇺🇸   | 🔒           |
| 🟢     | headcounter.org                                                     | 🇩🇪   | ✅           |
| 🟢     | heap.ovh                                                            | 🇨🇭   | ✅           |
| 🟢     | heapsort.de                                                         | 🇩🇪   | ✅           |
| 🔴     | heimanne.de                                                         | 🇩🇪   |              |
| ❌     | ~~heimathafen.no-ip.biz~~                                           | ❓   |              |
| 🟢     | heimgaertner.net                                                    | 🇩🇪   | 🔒           |
| 🔴     | hell.la                                                             | 🇩🇪   |              |
| ❌     | ~~hell.rodeo~~                                                      | ❓   |              |
| 🟢     | helldev.net                                                         | 🇬🇷   | 🔒           |
| 🟢     | help.nexentireczech.cz                                              | 🇨🇿   | 🔒           |
| 🟢     | hemmel.fr                                                           | 🇫🇷   | 🔒           |
| 🔴     | henhouse.im                                                         | 🇨🇦   |              |
| 🟢     | henze-online.de                                                     | 🇫🇷   | 🔒           |
| 🔴     | herag.xyz                                                           | 🇩🇪   |              |
| 🔴     | hertzchen.de                                                        | 🇩🇪   |              |
| ❌     | ~~hezner1.tk~~                                                      | ❓   |              |
| 🟢     | hi-low.eu                                                           | 🇵🇱   | ✅           |
| 🟢     | high-way.me                                                         | 🇳🇱   | ✅           |
| 🟢     | hijabber.com                                                        | 🇮🇩   | ✅           |
| 🔴     | hilses.de                                                           | 🇩🇪   |              |
| 🔴     | hitatiana.guia.nom.br                                               | 🇨🇦   |              |
| 🔴     | hive.oewf.org                                                       | 🇦🇹   |              |
| 🔴     | hklbgd.org                                                          | 🇷🇸   |              |
| 🟢     | hlad.org                                                            | 🇨🇿   | ✅           |
| 🟢     | hlpnet.dk                                                           | 🇩🇰   | ✅           |
| 🟢     | hoerist.com                                                         | 🇩🇪   | ✅           |
| 🟢     | holarse-linuxgaming.de                                              | 🇩🇪   | 🔒           |
| 🟢     | holypangolin.com                                                    | 🇩🇪   | ✅           |
| ❌     | ~~home.buta.moe~~                                                   | ❓   |              |
| 🔴     | home.langenscheidt.net                                              | 🇩🇪   |              |
| 🟢     | home.maneos.org                                                     | 🇬🇧   | 🔒           |
| ❌     | ~~home.zom.im~~                                                     | ❓   |              |
| 🔴     | hometogo.netcologne.de                                              | 🇩🇪   |              |
| 🟢     | honeypot.im                                                         | 🇫🇷   | 🔒           |
| 🔴     | honigdachse.de                                                      | 🇩🇪   |              |
| 🟢     | hookipa.net                                                         | 🇩🇪   | ✅           |
| 🟢     | hory.me                                                             | 🇫🇷   | ✅           |
| 🟢     | host.swoz.org                                                       | 🇵🇱   | ✅           |
| ❌     | ~~hostboss.support~~                                                | ❓   |              |
| 🟡     | hostit.de                                                           | ❓   |              |
| ❌     | ~~hostux.im~~                                                       | ❓   |              |
| 🟢     | hot-chilli.eu                                                       | 🇩🇪   | ✅           |
| 🟡     | hotmilk.space                                                       | 🇺🇸   |              |
| 🔴     | hotplate.co.nz                                                      | 🇳🇿   |              |
| 🟢     | hoyletech.com                                                       | ❓   | 🔒           |
| 🟢     | hqhost.net                                                          | 🇬🇧   | ✅           |
| 🔴     | hrc-stream-viott.vianeos.com                                        | 🇦🇪   |              |
| 🟡     | hribhrib.at                                                         | 🇩🇪   |              |
| 🟢     | huedepohl.de                                                        | 🇩🇪   | 🔒           |
| 🟢     | huedepohl.org                                                       | 🇩🇪   | 🔒           |
| 🔴     | hunnius.net                                                         | 🇩🇪   |              |
| 🟢     | i--b.com                                                            | 🇺🇸   | ✅           |
| 🔴     | i-dra-durch.de                                                      | 🇩🇪   |              |
| 🟡     | icanhasserver.com                                                   | 🇫🇷   |              |
| 🟡     | idash.org                                                           | 🇩🇪   |              |
| ❌     | ~~idata.dd-dns.de~~                                                 | ❓   |              |
| 🟢     | ideasonboard.com                                                    | 🇱🇺   | 🔒           |
| 🟢     | idlerelaychat.de                                                    | 🇩🇪   | 🔒           |
| 🟢     | idzaaus.org                                                         | 🇳🇱   | 🔒           |
| 🟢     | igniterealtime.org                                                  | 🇩🇪   | 🔒           |
| 🟢     | ijabber.win                                                         | 🇮🇩   | ✅           |
| 🟢     | iklad-chat.biz                                                      | 🇷🇴   | 🔒           |
| 🟢     | ilonagabor.de                                                       | 🇩🇪   | ✅           |
| 🟢     | iluha.de                                                            | 🇩🇪   | ✅           |
| ❌     | ~~im-fei-wergli.de~~                                                | ❓   |              |
| 🟢     | im.adaoh.net                                                        | 🇩🇪   | ✅           |
| 🟢     | im.ameci.org                                                        | 🇺🇸   | ✅           |
| 🟢     | im.apinc.org                                                        | 🇫🇷   | 🔒           |
| 🟢     | im.bahnhofquai.com                                                  | 🇨🇭   | 🔒           |
| ❌     | ~~im.baselab.org~~                                                  | ❓   |              |
| 🟢     | im.beneth.fr                                                        | 🇫🇷   | ✅           |
| 🟢     | im.bria-x.com                                                       | 🇺🇸   | ✅           |
| 🟡     | im.casablanca.cz                                                    | 🇨🇿   |              |
| ❌     | ~~im.cidcomm.com~~                                                  | ❓   |              |
| 🔴     | im.cyberjinh.fr                                                     | 🇫🇷   |              |
| 🟢     | im.diateam.net                                                      | 🇫🇷   | 🔒           |
| 🔴     | im.dsp3.org                                                         | 🇷🇺   |              |
| ❌     | ~~im.free-social.net~~                                              | ❓   |              |
| ❌     | ~~im.gobler.net~~                                                   | ❓   |              |
| 🟢     | im.heldenvz.de                                                      | 🇩🇪   | 🔒           |
| 🟢     | im.hot-chilli.eu                                                    | 🇩🇪   | ✅           |
| 🟢     | im.hot-chilli.net                                                   | 🇩🇪   | ✅           |
| 🟢     | im.ibs.dn.ua                                                        | 🇩🇪   | 🔒           |
| 🟢     | im.ichbinz.net                                                      | 🇩🇪   | ✅           |
| 🟢     | im.in-ulm.de                                                        | 🇩🇪   | ✅           |
| 🟢     | im.ipsolution.fr                                                    | 🇫🇷   | ✅           |
| 🟢     | im.itsfb.com                                                        | 🇵🇱   | ✅           |
| ❌     | ~~im.koderoot.net~~                                                 | ❓   |              |
| 🟢     | im.mikrocon.de                                                      | 🇮🇹   | ✅           |
| 🟢     | im.muje.fr                                                          | 🇫🇷   | 🔒           |
| 🟢     | im.muzeum-pribram.cz                                                | 🇨🇿   | 🔒           |
| ❌     | ~~im.neko.bar~~                                                     | ❓   |              |
| 🟡     | im.neum4nn.de                                                       | 🇩🇪   |              |
| ❌     | ~~im.nunction.net~~                                                 | ❓   |              |
| 🟡     | im.omfa.de                                                          | 🇩🇪   |              |
| ❌     | ~~im.openalgeria.org~~                                              | ❓   |              |
| ❌     | ~~im.openlibre.org~~                                                | ❓   |              |
| 🔴     | im.partage.renater.fr                                               | 🇫🇷   |              |
| ❌     | ~~im.proppower.de~~                                                 | ❓   |              |
| 🟢     | im.pyradonis.org                                                    | 🇩🇪   | 🔒           |
| 🟡     | im.reisiekspert.ee                                                  | 🇪🇪   |              |
| 🔴     | im.ruff.mobi                                                        | 🇨🇿   |              |
| ❌     | ~~im.schallert.org~~                                                | ❓   |              |
| 🟢     | im.schuetz-de.net                                                   | 🇩🇪   | 🔒           |
| 🔴     | im.servorobot.net                                                   | 🇫🇮   |              |
| 🟢     | im.sevatel.com                                                      | 🇳🇱   | ✅           |
| 🟢     | im.sorch.info                                                       | 🇩🇪   | 🔒           |
| ❌     | ~~im.thecyberdeck.xyz~~                                             | ❓   |              |
| 🟢     | im.tw.juiker.net                                                    | 🇹🇼   | ✅           |
| 🔴     | im.us.doctorgram.io                                                 | 🇺🇸   |              |
| 🟢     | im.usamimi.org                                                      | 🇺🇸   | 🔒           |
| 🟢     | im.virtualfreedom.de                                                | 🇩🇪   | ✅           |
| ❌     | ~~im.whateveritworks.org~~                                          | ❓   |              |
| ❌     | ~~im.yaziba.net~~                                                   | ❓   |              |
| 🟢     | im.yiny.org                                                         | 🇫🇷   | 🔒           |
| 🟢     | imfreedom.org                                                       | 🇺🇸   | 🔒           |
| 🟢     | imkws.de                                                            | 🇩🇪   | ✅           |
| 🟢     | immo.ru                                                             | 🇷🇺   | 🔒           |
| 🟢     | imp.comwave.net                                                     | 🇨🇦   | ✅           |
| 🟢     | imp.softphone.com                                                   | 🇺🇸   | ✅           |
| ❌     | ~~imp.uc.vodafone.co.nz~~                                           | ❓   |              |
| 🔴     | impa.me                                                             | 🇳🇱   |              |
| 🟢     | imperianer.de                                                       | 🇫🇮   | ✅           |
| 🔴     | improxy1.cloudpbx.dev.shawbusiness.ca                               | 🇨🇦   |              |
| 🔴     | imsg.ch                                                             | 🇩🇪   |              |
| ❌     | ~~inamatrix.xyz~~                                                   | ❓   |              |
| 🟢     | inax.fr                                                             | 🇳🇱   | 🔒           |
| ❌     | ~~inb4404.com~~                                                     | ❓   |              |
| ❌     | ~~inblack.biz~~                                                     | ❓   |              |
| 🟢     | incenp.org                                                          | 🇫🇷   | ✅           |
| 🟢     | inferencium.net                                                     | 🇬🇧   | ✅           |
| 🔴     | infinite.ai                                                         | 🇨🇦   |              |
| ❌     | ~~info-gu.ru~~                                                      | ❓   |              |
| 🔴     | info-screen.me                                                      | 🇩🇪   |              |
| 🟢     | infokom.tk.infokom.info                                             | 🇩🇪   | 🔒           |
| 🔴     | inforise.com.cn                                                     | 🇨🇳   |              |
| 🟢     | inhex.net                                                           | 🇩🇪   | ✅           |
| 🟢     | inittab.org                                                         | 🇫🇷   | 🔒           |
| 🟢     | innoko.eu                                                           | 🇫🇷   | ✅           |
| 🔴     | innovotel.com                                                       | 🇺🇸   |              |
| 🟢     | inode.pp.ru                                                         | 🇰🇿   | ✅           |
| ❌     | ~~insiberia.net~~                                                   | ❓   |              |
| 🔴     | insicuri.net                                                        | ❓   |              |
| 🟢     | inspirenet.org                                                      | 🇺🇸   | ✅           |
| 🟢     | insula.org.ua                                                       | 🇬🇧   | 🔒           |
| 🟢     | internetseide.de                                                    | 🇩🇪   | ✅           |
| 🔴     | intranet.leladou.fr                                                 | 🇫🇷   |              |
| 🔴     | intux.de                                                            | 🇩🇪   |              |
| 🟡     | inverse.chat                                                        | 🇩🇪   |              |
| 🟢     | iodoru.org                                                          | 🇩🇪   | ✅           |
| 🔴     | iovoid.com                                                          | 🇺🇸   |              |
| 🟢     | ipeex.de                                                            | 🇩🇪   | ✅           |
| 🟢     | ipipe.ru                                                            | 🇷🇺   | ✅           |
| ❌     | ~~iplayamong.us~~                                                   | ❓   |              |
| 🟢     | ipv5.fr                                                             | 🇩🇪   | 🔒           |
| 🟢     | iradio.crabdance.com                                                | 🇩🇪   | ✅           |
| 🟡     | irc.jabber.at                                                       | 🇦🇹   |              |
| 🟡     | irc.jabberfr.org                                                    | 🇫🇷   |              |
| 🔴     | irc.poez.io                                                         | 🇫🇷   |              |
| 🟢     | ircnow.org                                                          | 🇺🇸   | ✅           |
| ❌     | ~~irulan.top~~                                                      | ❓   |              |
| 🔴     | is-a-furry.org                                                      | 🇩🇪   |              |
| 🟢     | is.a.hacker.sx                                                      | 🇺🇸   | ✅           |
| 🟢     | isgeek.info                                                         | 🇩🇪   | ✅           |
| 🟢     | ishopper.info                                                       | 🇪🇬   | 🔒           |
| 🟢     | isomorphis.me                                                       | 🇫🇷   | 🔒           |
| 🔴     | isopres.de                                                          | 🇩🇪   |              |
| 🟢     | it4freedom.net                                                      | 🇧🇪   | 🔒           |
| 🟢     | ithnet.com                                                          | ❓   | ✅           |
| 🟢     | its.valsania.it                                                     | 🇮🇹   | 🔒           |
| 🔴     | itva.ru                                                             | 🇷🇺   |              |
| 🔴     | itzti.li                                                            | 🇨🇦   |              |
| 🟢     | iwilluseit.com                                                      | 🇳🇱   | ✅           |
| 🔴     | ixtran.net                                                          | 🇺🇸   |              |
| 🟡     | j.404.city                                                          | 🇦🇹   |              |
| 🟢     | j.cz                                                                | 🇨🇿   | ✅           |
| 🟢     | j.eniga.pl                                                          | 🇵🇱   | ✅           |
| 🟢     | j.geizer.com                                                        | 🇷🇺   | 🔒           |
| 🟢     | j.lexort.com                                                        | 🇺🇸   | ✅           |
| 🔴     | j.mps.cz                                                            | 🇨🇿   |              |
| 🔴     | j4bb3r.at                                                           | 🇩🇪   |              |
| 🟢     | j5lx.de                                                             | 🇩🇪   | ✅           |
| 🔴     | jab.cyberguerrilla.org                                              | 🇺🇸   |              |
| 🟡     | jab.im                                                              | 🇩🇪   |              |
| 🟢     | jab.rien.pl                                                         | 🇫🇷   | 🔒           |
| 🟢     | jab.undernet.cz                                                     | 🇨🇿   | ✅           |
| 🟢     | jab.unoamolti.net                                                   | 🇩🇪   | ✅           |
| 🟢     | jab01.workhost.de                                                   | 🇩🇪   | 🔒           |
| 🟢     | jabb.im                                                             | 🇨🇿   | ✅           |
| 🟢     | jabb.li                                                             | 🇨🇭   | ✅           |
| 🟢     | jabb.uk                                                             | 🇳🇱   | ✅           |
| 🟢     | jabb3r.de                                                           | 🇩🇪   | ✅           |
| 🟢     | jabb3r.org                                                          | 🇩🇪   | ✅           |
| 🟢     | jabbe.ru                                                            | 🇷🇺   | ✅           |
| 🟡     | jabber-dev.limetalk.com                                             | 🇨🇿   |              |
| 🔴     | jabber-germany.de                                                   | 🇩🇪   |              |
| 🟡     | jabber-gw.fmarier.org                                               | 🇨🇦   |              |
| 🟢     | jabber-hosting.de                                                   | 🇩🇪   | ✅           |
| 🟢     | jabber.59.ca                                                        | 🇨🇦   | 🔒           |
| 🟢     | jabber.5july.net                                                    | 🇸🇪   | 🔒           |
| 🟢     | jabber.absturztau.be                                                | 🇨🇭   | ✅           |
| 🟢     | jabber.abunchofthings.net                                           | 🇩🇪   | 🔒           |
| 🟢     | jabber.algebra20.de                                                 | 🇫🇷   | 🔒           |
| 🟢     | jabber.alleato.se                                                   | 🇫🇷   | 🔒           |
| ❌     | ~~jabber.alpha-labs.net~~                                           | ❓   |              |
| 🟢     | jabber.analog.red                                                   | 🇩🇪   | 🔒           |
| 🟡     | jabber.anongoth.pl                                                  | 🇵🇱   |              |
| 🟢     | jabber.antforge.org                                                 | 🇫🇷   | 🔒           |
| 🟢     | jabber.ap-wdsl.de                                                   | 🇩🇪   | ✅           |
| 🟢     | jabber.aquamaniac.de                                                | 🇩🇪   | ✅           |
| 🟢     | jabber.at                                                           | 🇦🇹   | 🔒           |
| 🟡     | jabber.atdot.eu                                                     | 🇱🇺   |              |
| ❌     | ~~jabber.autistici.org~~                                            | ❓   |              |
| 🟡     | jabber.average.org                                                  | 🇩🇪   |              |
| 🟡     | jabber.banuareload.com                                              | 🇺🇸   |              |
| 🟢     | jabber.belnet.be                                                    | 🇧🇪   | ✅           |
| ❌     | ~~jabber.benny.de~~                                                 | ❓   |              |
| 🟢     | jabber.binary-kitchen.de                                            | 🇩🇪   | 🔒           |
| 🟢     | jabber.bing-bong.de                                                 | 🇩🇪   | 🔒           |
| ❌     | ~~jabber.blah.im~~                                                  | ❓   |              |
| ❌     | ~~jabber.calyxinstitute.org~~                                       | ❓   |              |
| 🟡     | jabber.cat                                                          | 🇩🇪   |              |
| 🟢     | jabber.cc11.de                                                      | 🇩🇪   | ✅           |
| 🟢     | jabber.ccc.de                                                       | 🇩🇪   | ✅           |
| 🟢     | jabber.ccchb.de                                                     | 🇩🇪   | 🔒           |
| ❌     | ~~jabber.cd.chalmers.se~~                                           | ❓   |              |
| 🟡     | jabber.cdom.de                                                      | 🇩🇪   |              |
| 🟡     | jabber.ch3kr.net                                                    | 🇩🇪   |              |
| 🟢     | jabber.chaos-darmstadt.de                                           | 🇩🇪   | 🔒           |
| 🟢     | jabber.chaosbern.ch                                                 | 🇨🇭   | ✅           |
| 🟢     | jabber.chaostreff-bern.ch                                           | 🇨🇭   | ✅           |
| 🔴     | jabber.chaostreff-osnabrueck.de                                     | 🇩🇪   |              |
| 🟢     | jabber.chaostreffbern.ch                                            | 🇨🇭   | ✅           |
| 🟢     | jabber.chrstn.eu                                                    | 🇩🇪   | ✅           |
| 🟢     | jabber.club                                                         | 🇫🇷   | ✅           |
| 🟡     | jabber.coding4.coffee                                               | 🇩🇪   |              |
| 🟡     | jabber.coding4coffee.org                                            | 🇩🇪   |              |
| 🟢     | jabber.colgarra.priv.at                                             | 🇩🇪   | 🔒           |
| ❌     | ~~jabber.com.mx~~                                                   | ❓   |              |
| 🟢     | jabber.cz                                                           | 🇨🇿   | ✅           |
| 🔴     | jabber.daedelus.com                                                 | 🇺🇸   |              |
| 🟡     | jabber.darkosphere.fr                                               | 🇫🇷   |              |
| 🟢     | jabber.darmstadt.ccc.de                                             | 🇩🇪   | 🔒           |
| ❌     | ~~jabber.datahaven.in~~                                             | ❓   |              |
| 🔴     | jabber.datatravel.org                                               | 🇩🇪   |              |
| 🟢     | jabber.de                                                           | 🇩🇪   | ✅           |
| 🟢     | jabber.debrouillonet.org                                            | 🇫🇮   | ✅           |
| 🟡     | jabber.demter.com                                                   | 🇩🇪   |              |
| 🟢     | jabber.denx.de                                                      | 🇩🇪   | 🔒           |
| ❌     | ~~jabber.devicebox.de~~                                             | ❓   |              |
| 🟢     | jabber.dingshirn.de                                                 | 🇩🇪   | ✅           |
| 🟡     | jabber.doczkal.eu                                                   | 🇩🇪   |              |
| 🟢     | jabber.dol.ru                                                       | 🇷🇺   | ✅           |
| 🟢     | jabber.dosisoft.fr                                                  | 🇫🇷   | 🔒           |
| 🟢     | jabber.drpetervoigt.de                                              | 🇩🇪   | 🔒           |
| 🟢     | jabber.eryukov.net                                                  | 🇨🇿   | ✅           |
| 🟢     | jabber.escapecontrol.org                                            | 🇳🇱   | ✅           |
| 🟢     | jabber.ewetel.de                                                    | 🇩🇪   | 🔒           |
| 🟢     | jabber.fdn.fr                                                       | 🇫🇷   | 🔒           |
| 🔴     | jabber.feigin.com                                                   | 🇨🇭   |              |
| 🟢     | jabber.fjd.de                                                       | 🇩🇪   | ✅           |
| 🟢     | jabber.fly-aurich.de                                                | 🇳🇱   | ✅           |
| ❌     | ~~jabber.fm~~                                                       | ❓   |              |
| 🟢     | jabber.foebud.org                                                   | 🇩🇪   | ✅           |
| 🟢     | jabber.foo                                                          | 🇸🇪   | ✅           |
| 🔴     | jabber.foulab.org                                                   | 🇨🇦   |              |
| 🟢     | jabber.fr                                                           | 🇫🇷   | ✅           |
| 🟡     | jabber.franciliens.net                                              | 🇫🇷   |              |
| 🟢     | jabber.fsfe.org                                                     | 🇩🇪   | 🔒           |
| 🟢     | jabber.fsinf.at                                                     | 🇦🇹   | 🔒           |
| 🟢     | jabber.fu-berlin.de                                                 | 🇩🇪   | ✅           |
| 🟢     | jabber.gathered-geeks.org                                           | 🇩🇪   | 🔒           |
| 🟢     | jabber.gda.pl                                                       | 🇵🇱   | ✅           |
| ❌     | ~~jabber.gfz-potsdam.de~~                                           | ❓   |              |
| 🟢     | jabber.gg                                                           | 🇸🇪   | ✅           |
| 🟢     | jabber.gnupg.org                                                    | 🇩🇪   | 🔒           |
| 🟢     | jabber.gridcorner.net                                               | 🇩🇪   | 🔒           |
| 🟢     | jabber.grosbein.net                                                 | 🇩🇪   | 🔒           |
| 🔴     | jabber.guiard.org                                                   | 🇩🇪   |              |
| 🟢     | jabber.hacksaar.de                                                  | 🇩🇪   | 🔒           |
| ❌     | ~~jabber.hamburg.ccc.de~~                                           | ❓   |              |
| 🔴     | jabber.himbeeraffairs.de                                            | 🇨🇦   |              |
| 🟢     | jabber.holaschke.net                                                | 🇩🇪   | 🔒           |
| 🟢     | jabber.home.vdlinde.org                                             | 🇦🇹   | 🔒           |
| 🟢     | jabber.hot-chilli.eu                                                | 🇩🇪   | ✅           |
| 🟢     | jabber.hot-chilli.net                                               | 🇩🇪   | ✅           |
| 🔴     | jabber.hs-regensburg.de                                             | 🇩🇪   |              |
| 🟢     | jabber.icb.at                                                       | 🇦🇹   | ✅           |
| 🔴     | jabber.im                                                           | 🇳🇴   |              |
| 🟢     | jabber.in-berlin.de                                                 | 🇩🇪   | ✅           |
| 🟢     | jabber.int.uplex.de                                                 | 🇩🇪   | 🔒           |
| ❌     | ~~jabber.ipredator.se~~                                             | ❓   |              |
| 🟢     | jabber.ir                                                           | 🇸🇪   | ✅           |
| 🟢     | jabber.itm.osaka                                                    | 🇯🇵   | ✅           |
| 🔴     | jabber.jfengels.de                                                  | 🇩🇪   |              |
| 🟢     | jabber.justchat.de                                                  | 🇩🇪   | 🔒           |
| 🟢     | jabber.kai.cz                                                       | 🇨🇿   | ✅           |
| 🟢     | jabber.kini24.ru                                                    | 🇷🇺   | ✅           |
| 🔴     | jabber.kjsl.com                                                     | 🇺🇸   |              |
| 🟢     | jabber.klar.de                                                      | 🇩🇪   | 🔒           |
| 🟢     | jabber.klemmbroetchen.de                                            | 🇩🇪   | ✅           |
| ❌     | ~~jabber.l.autistici.org~~                                          | ❓   |              |
| 🟢     | jabber.la                                                           | 🇸🇪   | ✅           |
| 🔴     | jabber.lanfabrik.de                                                 | 🇩🇪   |              |
| ❌     | ~~jabber.lena.im~~                                                  | ❓   |              |
| 🟢     | jabber.limetalk.com                                                 | 🇨🇿   | 🔒           |
| ❌     | ~~jabber.lqdn.fr~~                                                  | ❓   |              |
| 🟢     | jabber.ly                                                           | 🇸🇪   | ✅           |
| 🟢     | jabber.markoviclan.info                                             | 🇦🇹   | 🔒           |
| ❌     | ~~jabber.markushupfauer.de~~                                        | ❓   |              |
| 🟢     | jabber.marmarek.net                                                 | 🇫🇷   | ✅           |
| 🟡     | jabber.matija-nalis.iz.hr                                           | 🇭🇷   |              |
| 🟢     | jabber.mcosys.de                                                    | 🇷🇺   | 🔒           |
| 🟢     | jabber.mediani.de                                                   | 🇩🇪   | ✅           |
| 🟢     | jabber.meta.net.nz                                                  | 🇳🇿   | 🔒           |
| 🟢     | jabber.mhprojects.net                                               | 🇩🇪   | ✅           |
| 🟢     | jabber.mindpool.net                                                 | 🇩🇪   | ✅           |
| 🟢     | jabber.minus273.org                                                 | 🇬🇧   | 🔒           |
| ❌     | ~~jabber.mis.ks.ua~~                                                | ❓   |              |
| 🟢     | jabber.missuweit.de                                                 | 🇩🇪   | 🔒           |
| ❌     | ~~jabber.moe~~                                                      | ❓   |              |
| 🔴     | jabber.moegen-wir.net                                               | 🇩🇪   |              |
| 🟢     | jabber.moutar.de                                                    | 🇩🇪   | 🔒           |
| 🟢     | jabber.n39.eu                                                       | 🇩🇪   | ✅           |
| 🟢     | jabber.n3u14nd.de                                                   | 🇩🇪   | 🔒           |
| 🟢     | jabber.nachtgeist.net                                               | 🇩🇪   | 🔒           |
| 🟢     | jabber.name                                                         | 🇳🇱   | ✅           |
| 🟢     | jabber.nerd2nerd.org                                                | 🇩🇪   | ✅           |
| 🔴     | jabber.nerdbase.de                                                  | 🇩🇪   |              |
| 🟢     | jabber.netzente.de                                                  | 🇩🇪   | 🔒           |
| 🔴     | jabber.neurosoft.pl                                                 | 🇵🇱   |              |
| 🟢     | jabber.nightquest.de                                                | 🇩🇪   | 🔒           |
| 🟢     | jabber.no                                                           | 🇳🇴   | ✅           |
| ❌     | ~~jabber.no-sense.net~~                                             | ❓   |              |
| 🟢     | jabber.node6.org                                                    | 🇩🇪   | ✅           |
| 🟢     | jabber.nr18.space                                                   | 🇩🇪   | 🔒           |
| 🟢     | jabber.nu                                                           | 🇺🇸   | ✅           |
| 🟢     | jabber.obspm.fr                                                     | 🇫🇷   | ✅           |
| 🟢     | jabber.octothorn.com                                                | 🇦🇺   | ✅           |
| ❌     | ~~jabber.one.com~~                                                  | ❓   |              |
| ⏳     | jabber.orca-central.de                                              | 🇩🇪   |              |
| 🟢     | jabber.org                                                          | 🇨🇦   | 🔒           |
| ❌     | ~~jabber.org.ua~~                                                   | ❓   |              |
| 🟢     | jabber.org.uk                                                       | 🇫🇮   | 🔒           |
| 🔴     | jabber.oth-regensburg.de                                            | 🇩🇪   |              |
| 🔴     | jabber.otr.im                                                       | 🇳🇱   |              |
| 🔴     | jabber.ovh                                                          | 🇵🇱   |              |
| 🟢     | jabber.owl-soft.de                                                  | 🇩🇪   | 🔒           |
| 🟢     | jabber.pflug-netz.de                                                | 🇩🇪   | 🔒           |
| 🟢     | jabber.phoerauf.de                                                  | 🇩🇪   | 🔒           |
| 🟢     | jabber.ping.de                                                      | 🇩🇪   | ✅           |
| 🟢     | jabber.plaguelands.de                                               | 🇩🇪   | ✅           |
| 🔴     | jabber.pro                                                          | 🇨🇦   |              |
| ❌     | ~~jabber.pro-direct-finance.com~~                                   | ❓   |              |
| 🟢     | jabber.quintra.de                                                   | 🇩🇪   | 🔒           |
| 🟢     | jabber.ralfj.de                                                     | 🇩🇪   | 🔒           |
| ❌     | ~~jabber.random-hero.com~~                                          | ❓   |              |
| 🟢     | jabber.re                                                           | 🇷🇺   | ✅           |
| 🟢     | jabber.regensburg-repariert.de                                      | 🇩🇪   | 🔒           |
| 🟢     | jabber.rince.de                                                     | 🇩🇪   | ✅           |
| 🟢     | jabber.rmdir.de                                                     | 🇩🇪   | 🔒           |
| 🟢     | jabber.rocks                                                        | 🇩🇪   | 🔒           |
| 🟢     | jabber.ronnas.de                                                    | 🇩🇪   | ✅           |
| 🟢     | jabber.root.cz                                                      | 🇨🇿   | ✅           |
| 🔴     | jabber.roteserver.de                                                | 🇩🇪   |              |
| 🟢     | jabber.rptd.ch                                                      | 🇨🇭   | ✅           |
| 🟢     | jabber.ru                                                           | 🇩🇪   | ✅           |
| ❌     | ~~jabber.ruhr-uni-bochum.de~~                                       | ❓   |              |
| 🟢     | jabber.runout.at                                                    | 🇦🇹   | 🔒           |
| 🔴     | jabber.rwth-aachen.de                                               | 🇩🇪   |              |
| 🟢     | jabber.sa                                                           | 🇸🇪   | ✅           |
| 🟡     | jabber.sbs-braungardt.de                                            | 🇩🇪   |              |
| 🟢     | jabber.schnied.net                                                  | 🇩🇪   | 🔒           |
| 🟢     | jabber.schrolli.com                                                 | 🇩🇪   | 🔒           |
| 🔴     | jabber.scudcrm.com                                                  | 🇫🇮   |              |
| 🟢     | jabber.sdinet.de                                                    | 🇩🇪   | ✅           |
| 🟢     | jabber.semitronik.net                                               | 🇩🇪   | ✅           |
| 🟢     | jabber.siedziba.pl                                                  | 🇵🇱   | ✅           |
| 🔴     | jabber.sirboi.com                                                   | 🇺🇸   |              |
| 🟢     | jabber.sirkephas.com                                                | 🇺🇸   | ✅           |
| 🟢     | jabber.sk                                                           | 🇨🇿   | ✅           |
| 🔴     | jabber.sklemer.de                                                   | 🇩🇪   |              |
| 🟢     | jabber.spoje.net                                                    | 🇨🇿   | ✅           |
| 🟡     | jabber.starz0r.com                                                  | 🇺🇸   |              |
| 🟢     | jabber.strategyobject.net                                           | 🇧🇬   | 🔒           |
| 🟢     | jabber.stromausfall.biz                                             | 🇩🇪   | 🔒           |
| 🟢     | jabber.systemausfall.org                                            | 🇩🇪   | ✅           |
| ❌     | ~~jabber.tanjeff.net~~                                              | ❓   |              |
| 🟢     | jabber.teamidiot.de                                                 | 🇫🇷   | 🔒           |
| 🟢     | jabber.thehappy.de                                                  | 🇩🇪   | ✅           |
| 🟢     | jabber.tnix.de                                                      | 🇩🇪   | 🔒           |
| 🟢     | jabber.today                                                        | 🇺🇸   | ✅           |
| 🟢     | jabber.tokkee.org                                                   | 🇫🇷   | 🔒           |
| 🔴     | jabber.tomatnoe-pivo.com                                            | 🇨🇦   |              |
| 🟢     | jabber.town-square.de                                               | 🇩🇪   | ✅           |
| 🟢     | jabber.tux.bz                                                       | 🇫🇮   | ✅           |
| 🟢     | jabber.tuxcode.org                                                  | 🇫🇷   | 🔒           |
| 🟢     | jabber.tw                                                           | 🇸🇪   | ✅           |
| 🟢     | jabber.ua                                                           | 🇳🇱   | ✅           |
| ❌     | ~~jabber.ufanet.ru~~                                                | ❓   |              |
| 🟢     | jabber.uni-greifswald.de                                            | 🇩🇪   | 🔒           |
| 🟢     | jabber.unixadm.org                                                  | 🇩🇪   | 🔒           |
| 🔴     | jabber.uvm.edu                                                      | 🇺🇸   |              |
| 🟢     | jabber.vg                                                           | 🇵🇪   | ✅           |
| 🟢     | jabber.vikings.net                                                  | 🇩🇪   | ✅           |
| ❌     | ~~jabber.virtual-structures.org~~                                   | ❓   |              |
| 🟢     | jabber.vorlons.info                                                 | 🇫🇮   | 🔒           |
| 🟢     | jabber.vosla.com                                                    | 🇩🇪   | 🔒           |
| 🔴     | jabber.voucher-v.com                                                | 🇸🇬   |              |
| 🟢     | jabber.vulgrim.de                                                   | 🇩🇪   | 🔒           |
| 🟢     | jabber.warpnine.de                                                  | 🇩🇪   | 🔒           |
| 🟡     | jabber.wavecon.de                                                   | 🇩🇪   |              |
| 🟢     | jabber.weimarnetz.de                                                | 🇩🇪   | ✅           |
| 🟡     | jabber.windfluechter.net                                            | 🇩🇪   |              |
| 🟢     | jabber.woffs.de                                                     | 🇳🇱   | 🔒           |
| 🟢     | jabber.world                                                        | 🇩🇪   | ✅           |
| 🔴     | jabber.xdelatour.fr                                                 | 🇳🇱   |              |
| 🟢     | jabber.zlatk0.net                                                   | 🇦🇹   | 🔒           |
| ❌     | ~~jabber.zone~~                                                     | ❓   |              |
| 🟢     | jabber.zywietz.net                                                  | 🇩🇪   | 🔒           |
| 🟢     | jabber4u.de                                                         | 🇩🇪   | ✅           |
| ❌     | ~~jabberchat.org~~                                                  | ❓   |              |
| 🟡     | jabberd.draugr.de                                                   | 🇩🇪   |              |
| 🟡     | jabberd.jabber.ccc.de                                               | 🇩🇪   |              |
| 🟢     | jabberes.org                                                        | 🇩🇪   | ✅           |
| 🟡     | jabberforum.de                                                      | 🇩🇪   |              |
| 🟢     | jabberfr.org                                                        | 🇫🇷   | 🔒           |
| ❌     | ~~jabberhead.tk~~                                                   | ❓   |              |
| 🟢     | jabberix.com                                                        | 🇮🇩   | ✅           |
| ❌     | ~~jabberme.de~~                                                     | ❓   |              |
| 🟢     | jabberon.ru                                                         | 🇳🇱   | ✅           |
| 🔴     | jabberpl.org                                                        | 🇫🇷   |              |
| 🟢     | jabbers.one                                                         | 🇩🇪   | 🔒           |
| ❌     | ~~jabbertrx.com~~                                                   | ❓   |              |
| 🟡     | jabberwiki.de                                                       | 🇩🇪   |              |
| 🔴     | jabberwocky.rocks                                                   | 🇩🇪   |              |
| 🟢     | jabberworld.info                                                    | 🇳🇱   | ✅           |
| 🟢     | jabberx.cc                                                          | 🇫🇷   | ✅           |
| 🟢     | jabberx.com                                                         | 🇫🇷   | ✅           |
| 🟢     | jabberx.io                                                          | 🇫🇷   | ✅           |
| 🟢     | jabberx.net                                                         | 🇫🇷   | ✅           |
| 🟢     | jabberx.ru                                                          | 🇫🇷   | ✅           |
| 🟢     | jabberzac.org                                                       | 🇦🇺   | ✅           |
| ❌     | ~~jabbi.pl~~                                                        | ❓   |              |
| 🟢     | jabbim.club                                                         | 🇨🇿   | ✅           |
| 🟢     | jabbim.com                                                          | 🇨🇿   | ✅           |
| 🟢     | jabbim.cz                                                           | 🇨🇿   | ✅           |
| 🟢     | jabbim.hu                                                           | 🇭🇺   | 🔒           |
| ❌     | ~~jabbim.org~~                                                      | ❓   |              |
| 🟢     | jabbim.pl                                                           | 🇨🇿   | ✅           |
| 🟢     | jabbim.rocks                                                        | 🇨🇿   | ✅           |
| 🟢     | jabbim.ru                                                           | 🇨🇿   | 🔒           |
| 🟢     | jabbim.sk                                                           | 🇨🇿   | 🔒           |
| ❌     | ~~jabbtech.net~~                                                    | ❓   |              |
| 🟢     | jabbxi.de                                                           | 🇩🇪   | ✅           |
| 🟢     | jabeo.net                                                           | 🇫🇷   | 🔒           |
| 🟢     | jabjab.de                                                           | 🇩🇪   | ✅           |
| 🔴     | jabme.cloud                                                         | 🇨🇦   |              |
| 🟢     | jabster.pl                                                          | 🇨🇿   | 🔒           |
| ❌     | ~~jackal.im~~                                                       | ❓   |              |
| ❌     | ~~jackpoint.virtadpt.net~~                                          | ❓   |              |
| 🔴     | jakalx.net                                                          | 🇩🇪   |              |
| 🟢     | jan-st.de                                                           | 🇩🇪   | ✅           |
| 🟢     | jappix.com                                                          | 🇩🇪   | ✅           |
| 🟢     | jar147.de                                                           | 🇩🇪   | ✅           |
| ❌     | ~~jaroslav.jsxc.ch~~                                                | ❓   |              |
| 🔴     | jb.cgpgroup.de                                                      | 🇷🇺   |              |
| 🟢     | jb.dflash.co.id                                                     | 🇸🇬   | 🔒           |
| 🟢     | jban.de                                                             | 🇩🇪   | 🔒           |
| ❌     | ~~jbb.ddns.net~~                                                    | ❓   |              |
| 🟢     | jblis.xyz                                                           | 🇫🇮   | 🔒           |
| ❌     | ~~jcv.nat.cu~~                                                      | ❓   |              |
| 🟢     | jehle-net.de                                                        | 🇩🇪   | ✅           |
| 🔴     | jeroendeneef.com                                                    | 🇫🇷   |              |
| 🔴     | jeve.rs                                                             | 🇩🇪   |              |
| 🟢     | jezekus.net                                                         | 🇨🇿   | ✅           |
| 🟢     | jiaxu.site                                                          | 🇭🇰   | ✅           |
| 🟢     | jid.pl                                                              | 🇵🇱   | 🔒           |
| 🟢     | jix.im                                                              | 🇵🇱   | ✅           |
| ❌     | ~~jmessanger.ml~~                                                   | ❓   |              |
| 🟡     | jmp.chat                                                            | 🇨🇦   |              |
| 🟡     | joinjabber.org                                                      | 🇪🇸   |              |
| 🟢     | jon.eus                                                             | 🇫🇷   | 🔒           |
| 🔴     | jorgas.eu                                                           | 🇩🇪   |              |
| 🟢     | jorin.se                                                            | 🇺🇸   | ✅           |
| 🟢     | jotwewe.de                                                          | 🇩🇪   | ✅           |
| 🟢     | jp-dev.org                                                          | 🇩🇪   | 🔒           |
| ❌     | ~~jrauza.tk~~                                                       | ❓   |              |
| ❌     | ~~jsnm.ga~~                                                         | ❓   |              |
| ❌     | ~~jsxc.ch~~                                                         | ❓   |              |
| 🔴     | jsxc.org                                                            | 🇩🇪   |              |
| 🟢     | juforum.de                                                          | 🇩🇪   | 🔒           |
| 🟢     | jugendhacker.de                                                     | 🇫🇷   | ✅           |
| 🟢     | juniorjpdj.pl                                                       | 🇵🇱   | ✅           |
| 🔴     | junta.pl                                                            | 🇵🇱   |              |
| 🟢     | justinvansteijn.nl                                                  | 🇳🇱   | ✅           |
| 🔴     | jywng.org                                                           | ❓   |              |
| 🔴     | k-fortytwo.de                                                       | 🇩🇪   |              |
| 🟢     | k2c42.dy.fi                                                         | 🇫🇮   | ✅           |
| 🔴     | k7m.de                                                              | 🇩🇪   |              |
| 🟢     | k8n.de                                                              | 🇩🇪   | ✅           |
| 🔴     | kack.it                                                             | 🇩🇪   |              |
| 🟢     | kaffeekrone.de                                                      | 🇩🇪   | 🔒           |
| ❌     | ~~kagouille.fr~~                                                    | ❓   |              |
| 🟢     | kahakai.de                                                          | 🇩🇪   | ✅           |
| 🟢     | kaidan.im                                                           | 🇫🇮   | ✅           |
| 🟢     | kanojo.de                                                           | 🇫🇮   | 🔒           |
| 🔴     | kasad.com                                                           | 🇺🇸   |              |
| ❌     | ~~katadikos.gr~~                                                    | ❓   |              |
| 🔴     | katchat.ddns.net                                                    | 🇦🇷   |              |
| 🟢     | kaufmann.site                                                       | 🇩🇪   | 🔒           |
| 🟢     | kawaihae.de                                                         | 🇩🇪   | 🔒           |
| ⏳     | kchat.port0.org                                                     | 🇯🇵   |              |
| ❌     | ~~kdktech.com~~                                                     | ❓   |              |
| 🔴     | keks.ri-kon.de                                                      | 🇩🇪   |              |
| ❌     | ~~keppe.org~~                                                       | ❓   |              |
| ❌     | ~~ketchupma.io~~                                                    | ❓   |              |
| ❌     | ~~kewl.chat~~                                                       | ❓   |              |
| 🔴     | kgma.de                                                             | 🇩🇪   |              |
| 🟢     | kiess.onl                                                           | 🇩🇪   | ✅           |
| 🟡     | kirrus.co.uk                                                        | 🇳🇱   |              |
| 🔴     | kita-doberlug.de                                                    | 🇩🇪   |              |
| 🔴     | kitsune.one                                                         | 🇺🇸   |              |
| 🔴     | kitty.social                                                        | 🇨🇦   |              |
| 🟢     | kl.netlib.re                                                        | 🇫🇷   | 🔒           |
| 🟢     | klamotte-net.asuscomm.com                                           | 🇦🇹   | ✅           |
| 🔴     | kleinrot.net                                                        | 🇩🇪   |              |
| ❌     | ~~klemenz.email~~                                                   | ❓   |              |
| 🟢     | klimach.family                                                      | 🇩🇪   | 🔒           |
| 🔴     | kload.fr                                                            | 🇫🇮   |              |
| 🟢     | knop.eu                                                             | ❓   | 🔒           |
| 🔴     | kode.im                                                             | 🇨🇦   |              |
| 🟢     | kokoti.org                                                          | 🇨🇿   | 🔒           |
| 🔴     | kolporter.com.pl                                                    | 🇵🇱   |              |
| 🔴     | komunikator.clarena.pl                                              | 🇵🇱   |              |
| 🟢     | komunikator.umk.pl                                                  | 🇵🇱   | 🔒           |
| 🔴     | kontu.dy.fi                                                         | 🇫🇮   |              |
| 🟢     | konuro.net                                                          | 🇳🇱   | ✅           |
| 🟡     | kosmos.chat                                                         | 🇩🇪   |              |
| 🟢     | kosmos.org                                                          | 🇩🇪   | ✅           |
| 🟢     | kousu.ca                                                            | 🇳🇱   | ✅           |
| 🟢     | krakhofer.org                                                       | 🇨🇦   | 🔒           |
| 🟢     | kralovic.org                                                        | 🇨🇭   | 🔒           |
| 🟢     | krap.dk                                                             | 🇩🇰   | 🔒           |
| 🔴     | krasnodar.one                                                       | ❓   |              |
| 🟢     | kreutzer.li                                                         | 🇩🇪   | 🔒           |
| 🟢     | krieghof.dev                                                        | 🇦🇹   | ✅           |
| 🟢     | kristof.cz                                                          | 🇨🇿   | ✅           |
| ❌     | ~~kroleg.tk~~                                                       | ❓   |              |
| 🟢     | kropotk.in                                                          | 🇨🇦   | 🔒           |
| 🔴     | krutt.org                                                           | ❓   |              |
| ❌     | ~~kuketz-lab.de~~                                                   | ❓   |              |
| 🔴     | kumi.chat                                                           | 🇺🇸   |              |
| ❌     | ~~kureha.love~~                                                     | ❓   |              |
| 🔴     | kusoneko.moe                                                        | 🇨🇦   |              |
| 🔴     | kwoh.de                                                             | 🇩🇪   |              |
| 🔴     | kx28.de                                                             | 🇫🇮   |              |
| 🔴     | kyoko-project.wer.ee                                                | 🇫🇮   |              |
| ❌     | ~~kyokoproject.freemyip.com~~                                       | ❓   |              |
| ❌     | ~~laberzentrale.de~~                                                | ❓   |              |
| 🔴     | laborversuch.de                                                     | 🇩🇪   |              |
| 🟢     | lacti.de                                                            | 🇩🇪   | ✅           |
| 🟢     | laeti.de                                                            | 🇩🇪   | ✅           |
| 🟢     | lahokanto.fi                                                        | 🇫🇮   | ✅           |
| 🟢     | lain.church                                                         | 🇨🇦   | 🔒           |
| 🔴     | lain.day                                                            | 🇮🇩   |              |
| 🟢     | lain.rocks                                                          | 🇫🇷   | ✅           |
| 🟢     | landofkittens.club                                                  | 🇫🇮   | 🔒           |
| 🔴     | larima77767.ddns.net                                                | 🇩🇪   |              |
| 🟢     | larma.de                                                            | 🇩🇪   | ✅           |
| 🟢     | lattke.com                                                          | 🇩🇪   | ✅           |
| 🟢     | laval.me                                                            | 🇫🇷   | 🔒           |
| 🟢     | lebihan.pl                                                          | 🇵🇱   | ✅           |
| 🔴     | ledstrain.org                                                       | 🇨🇦   |              |
| 🔴     | legends.im                                                          | 🇩🇪   |              |
| 🟢     | lemmy.eco.br                                                        | 🇨🇦   | 🔒           |
| 🟢     | leolox.ddns.net                                                     | 🇩🇪   | 🔒           |
| 🟢     | lethyro.net                                                         | 🇩🇪   | ✅           |
| 🔴     | letopolis.de                                                        | 🇩🇪   |              |
| 🔴     | lexi.info.tm                                                        | 🇫🇮   |              |
| 🔴     | lgy.fr                                                              | 🇫🇷   |              |
| 🔴     | liberasys.com                                                       | 🇫🇷   |              |
| 🟢     | liberta.casa                                                        | 🇫🇮   | ✅           |
| 🔴     | libra.akhdani.net                                                   | 🇮🇩   |              |
| 🟢     | libre-chat.net                                                      | 🇩🇪   | ✅           |
| 🔴     | librem.one                                                          | 🇺🇸   |              |
| ❌     | ~~libretank.org~~                                                   | ❓   |              |
| ❌     | ~~libretux.com~~                                                    | ❓   |              |
| 🔴     | lichniy.xyz                                                         | 🇺🇸   |              |
| 🔴     | lightwitch.org                                                      | 🇮🇹   |              |
| 🟢     | lindachan.net                                                       | 🇳🇱   | 🔒           |
| 🟢     | lindeas.com                                                         | 🇫🇷   | ✅           |
| 🟢     | linux.monster                                                       | 🇩🇪   | ✅           |
| ❌     | ~~linuxcult.net~~                                                   | ❓   |              |
| 🟡     | linuxkompis.se                                                      | 🇸🇪   |              |
| 🟢     | linuxoid.in                                                         | 🇳🇱   | ✅           |
| 🔴     | linuxrocks.online                                                   | 🇺🇸   |              |
| 🟢     | linuxtrent.it                                                       | 🇩🇪   | ✅           |
| ❌     | ~~lisu.ml~~                                                         | ❓   |              |
| 🟢     | lithio.fr                                                           | 🇫🇷   | 🔒           |
| 🟢     | litza.de                                                            | 🇩🇪   | 🔒           |
| ❌     | ~~litzwire.io~~                                                     | ❓   |              |
| 🟢     | liuyue.ovh                                                          | 🇩🇪   | 🔒           |
| ❌     | ~~lmfaob.com~~                                                      | ❓   |              |
| 🔴     | logografos.com                                                      | 🇺🇸   |              |
| ❌     | ~~logorroici.org~~                                                  | ❓   |              |
| 🟢     | lool.crabdance.com                                                  | 🇪🇸   | 🔒           |
| ❌     | ~~loprice.flaxseed-ss.com~~                                         | ❓   |              |
| 🔴     | loranger.xyz                                                        | 🇨🇦   |              |
| 🟡     | lore.bra.it4freedom.net                                             | 🇧🇪   |              |
| ❌     | ~~loskiq.com~~                                                      | ❓   |              |
| 🟢     | lot.chat                                                            | 🇺🇸   | 🔒           |
| 🔴     | lotus.im                                                            | 🇺🇸   |              |
| 🔴     | louiz.org                                                           | 🇫🇷   |              |
| 🟢     | loxot.eu                                                            | 🇩🇪   | 🔒           |
| 🟢     | lphabet.in                                                          | 🇩🇪   | ✅           |
| ❌     | ~~lsd-25.ru~~                                                       | ❓   |              |
| 🔴     | lspe.org                                                            | 🇬🇧   |              |
| 🔴     | lublin.se                                                           | 🇸🇪   |              |
| 🔴     | ludenfabrik.de                                                      | 🇩🇪   |              |
| 🔴     | luevano.xyz                                                         | 🇺🇸   |              |
| 🔴     | lukeychat.p7.de                                                     | ❓   |              |
| 🟢     | lumanet.de                                                          | 🇩🇪   | 🔒           |
| 🟢     | lumpi.kilroi.de                                                     | 🇩🇪   | ✅           |
| ❌     | ~~lunasilvana.xyz~~                                                 | ❓   |              |
| 🔴     | lupia.eu                                                            | 🇩🇪   |              |
| 🟢     | lurk.org                                                            | 🇦🇹   | ✅           |
| 🟢     | luxx-area.de                                                        | 🇩🇪   | 🔒           |
| 🔴     | lyta.org                                                            | 🇫🇷   |              |
| 🟢     | lz5.at                                                              | 🇦🇹   | ✅           |
| 🟢     | m-to.de                                                             | 🇩🇪   | ✅           |
| 🟢     | m.syogm.com                                                         | 🇳🇴   | 🔒           |
| 🟢     | m120.de                                                             | 🇩🇪   | ✅           |
| 🔴     | m2m.imt.fm                                                          | 🇫🇷   |              |
| 🟢     | macaw.me                                                            | 🇫🇷   | 🔒           |
| 🟢     | machinistfarm.live                                                  | 🇺🇸   | ✅           |
| 🟢     | mackenba.ch                                                         | 🇫🇮   | ✅           |
| 🔴     | mage.party                                                          | 🇮🇳   |              |
| 🔴     | magicalmirro.red                                                    | 🇨🇦   |              |
| 🟢     | magicbroccoli.de                                                    | 🇩🇪   | ✅           |
| 🟢     | magierenklave.de                                                    | 🇩🇪   | ✅           |
| ❌     | ~~mail.dti888.com~~                                                 | ❓   |              |
| 🔴     | mail.emhmki.org                                                     | 🇺🇸   |              |
| 🟢     | mail.kohlmorgen.net                                                 | 🇩🇪   | 🔒           |
| 🟢     | mail.uni-kl.de                                                      | 🇩🇪   | 🔒           |
| 🟢     | mailbox.bz                                                          | 🇩🇪   | 🔒           |
| 🟢     | mailbox.org                                                         | 🇩🇪   | 🔒           |
| ❌     | ~~maildist.ro~~                                                     | ❓   |              |
| 🟢     | mailfr.com                                                          | 🇫🇷   | 🔒           |
| 🟢     | mailtopf.de                                                         | 🇩🇪   | 🔒           |
| 🟢     | mainframe.io                                                        | 🇩🇪   | ✅           |
| 🟢     | malhas.de                                                           | 🇩🇪   | 🔒           |
| 🟢     | mallernu.net                                                        | 🇩🇪   | 🔒           |
| ❌     | ~~malte.pl~~                                                        | ❓   |              |
| 🟢     | malze.eu                                                            | ❓   | 🔒           |
| 🟢     | mandelbrot.zaphods.net                                              | 🇩🇪   | 🔒           |
| 🔴     | mander.xyz                                                          | 🇳🇱   |              |
| 🟢     | mandrakata.org                                                      | 🇩🇪   | ✅           |
| 🟢     | maneos.org                                                          | 🇬🇧   | 🔒           |
| 🟢     | marc-o.win                                                          | 🇫🇷   | 🔒           |
| 🟢     | marcansoft.com                                                      | 🇩🇪   | ✅           |
| 🟢     | marekfoss.org                                                       | 🇬🇧   | ✅           |
| 🔴     | marevalo.net                                                        | 🇪🇸   |              |
| 🟢     | martin.org.es                                                       | 🇮🇹   | ✅           |
| ❌     | ~~marxist.club~~                                                    | ❓   |              |
| 🔴     | masenok.net                                                         | 🇫🇷   |              |
| 🔴     | mash.im                                                             | 🇩🇪   |              |
| 🔴     | mass-trespass.uk                                                    | 🇩🇪   |              |
| 🟢     | mastersword.de                                                      | 🇩🇪   | ✅           |
| 🔴     | mastodon.host                                                       | ❓   |              |
| 🔴     | mastodont.cat                                                       | 🇫🇮   |              |
| 🔴     | masultan.xyz                                                        | 🇨🇦   |              |
| ❌     | ~~matrix.org.ua~~                                                   | ❓   |              |
| ❌     | ~~matterbridge.de~~                                                 | ❓   |              |
| 🟢     | matthewwild.co.uk                                                   | 🇬🇧   | 🔒           |
| 🔴     | mattrude.com                                                        | 🇨🇦   |              |
| 🔴     | mattty.cz                                                           | 🇨🇿   |              |
| 🟢     | mayer.rocks                                                         | 🇫🇷   | ✅           |
| 🟢     | mbl.social                                                          | 🇺🇸   | ✅           |
| ❌     | ~~mdengine.my.id~~                                                  | ❓   |              |
| ⏳     | mdosch.de                                                           | 🇩🇪   |              |
| 🟢     | me0w.net                                                            | 🇮🇹   | 🔒           |
| 🟢     | meckerspace.de                                                      | 🇺🇸   | ✅           |
| 🔴     | meejah.ca                                                           | 🇺🇸   |              |
| 🟢     | meet.4gh.eu                                                         | 🇫🇮   | ✅           |
| ❌     | ~~meet.nicode.net~~                                                 | ❓   |              |
| 🟢     | meet.syspart.net                                                    | 🇩🇪   | 🔒           |
| 🔴     | meet.uc.v-tservices.com                                             | 🇮🇹   |              |
| 🟢     | meinecke.com.de                                                     | 🇩🇪   | 🔒           |
| 🟡     | mellium.chat                                                        | 🇨🇦   |              |
| 🟢     | meowr.ru                                                            | 🇫🇷   | 🔒           |
| 🟢     | mercurius.teckids.org                                               | 🇩🇪   | ✅           |
| 🔴     | mersh.com                                                           | 🇺🇸   |              |
| 🟢     | meskalero.de                                                        | 🇩🇪   | ✅           |
| 🟢     | messaging.hullabaluh.ch                                             | 🇩🇪   | ✅           |
| ❌     | ~~messaging.jacobboily.network~~                                    | ❓   |              |
| 🟢     | messenger.gei.de                                                    | 🇩🇪   | 🔒           |
| 🟢     | messenger.xy-space.de                                               | 🇫🇮   | 🔒           |
| ❌     | ~~messua.online~~                                                   | ❓   |              |
| 🟢     | meta.firetribe.org                                                  | 🇨🇦   | ✅           |
| 🟢     | metacode.biz                                                        | 🇳🇱   | 🔒           |
| 🟢     | metani.cc                                                           | 🇩🇪   | ✅           |
| ❌     | ~~metaversum.wtf~~                                                  | ❓   |              |
| 🟢     | mfnd.ru                                                             | 🇷🇺   | ✅           |
| ❌     | ~~mgdz.dev~~                                                        | ❓   |              |
| 🟢     | mh.am                                                               | 🇺🇸   | ✅           |
| 🔴     | miguetech.com                                                       | 🇨🇦   |              |
| 🟢     | miharu.dedyn.io                                                     | 🇩🇪   | ✅           |
| 🟢     | mihnea.net                                                          | 🇳🇱   | ✅           |
| 🟢     | militant.es                                                         | 🇫🇷   | 🔒           |
| ❌     | ~~millenium.red~~                                                   | ❓   |              |
| 🔴     | mingdada.xyz                                                        | 🇩🇪   |              |
| 🟢     | minimoo.eu                                                          | 🇩🇪   | ✅           |
| 🟢     | mint.lgbt                                                           | 🇳🇱   | ✅           |
| 🟡     | minus273.org                                                        | 🇬🇧   |              |
| 🟢     | miradordemontepinar.net                                             | 🇪🇸   | 🔒           |
| 🟢     | mister-muffin.de                                                    | 🇩🇪   | 🔒           |
| 🟢     | mitm.cz                                                             | 🇨🇿   | 🔒           |
| 🔴     | mksgrd.ru                                                           | 🇩🇪   |              |
| 🟢     | mnot.net                                                            | 🇺🇸   | 🔒           |
| 🟢     | momi.ca                                                             | 🇨🇦   | ✅           |
| 🟢     | monanderos.fr                                                       | 🇫🇷   | ✅           |
| ❌     | ~~monitel.my.id~~                                                   | ❓   |              |
| 🟢     | monocles.eu                                                         | 🇩🇪   | ✅           |
| 🔴     | monsterpinguin.de                                                   | 🇫🇷   |              |
| 🟢     | moosbee.de                                                          | 🇩🇪   | 🔒           |
| 🔴     | motoit.net                                                          | 🇫🇷   |              |
| 🟡     | mount.jabber.at                                                     | 🇦🇹   |              |
| 🟡     | mov.im                                                              | 🇩🇪   |              |
| 🟡     | movim.chatterboxtown.us                                             | 🇺🇸   |              |
| 🟢     | movim.eu                                                            | 🇩🇪   | ✅           |
| ❌     | ~~mplx.ml~~                                                         | ❓   |              |
| 🟢     | mpro.la                                                             | 🇷🇺   | ✅           |
| 🟢     | mps.org.uy                                                          | 🇺🇾   | 🔒           |
| 🟢     | mraw.org                                                            | 🇫🇷   | ✅           |
| 🟢     | mrman.org                                                           | 🇺🇸   | 🔒           |
| 🟢     | msg-prod.outfrontmediadpo.com                                       | 🇺🇸   | 🔒           |
| 🟢     | msg.artcomix.com                                                    | 🇳🇱   | 🔒           |
| ❌     | ~~msg.outerrealm.net~~                                              | ❓   |              |
| 🔴     | msg.si.treeresources.mo                                             | 🇸🇬   |              |
| ❌     | ~~mstdn.design~~                                                    | ❓   |              |
| 🟢     | mttv.eu                                                             | 🇩🇪   | ✅           |
| 🟢     | muandit.de                                                          | 🇩🇪   | ✅           |
| 🔴     | mubavoice.com                                                       | 🇮🇳   |              |
| 🟡     | muc.erincandescent.net                                              | 🇳🇱   |              |
| 🟡     | muc.fossgalaxy.com                                                  | 🇬🇧   |              |
| 🔴     | muc.jabber.rwth-aachen.de                                           | 🇩🇪   |              |
| 🟡     | muc.meowr.ru                                                        | 🇫🇷   |              |
| 🟡     | muc.poez.io                                                         | 🇫🇷   |              |
| 🟡     | muc.sok.ai                                                          | 🇩🇪   |              |
| 🟡     | muc.synnefo.oscillate.gr                                            | 🇩🇪   |              |
| 🔴     | muc.tigase.org                                                      | 🇺🇸   |              |
| 🟢     | mudrak.name                                                         | 🇨🇿   | 🔒           |
| 🟢     | mukedues.de                                                         | 🇩🇪   | 🔒           |
| ❌     | ~~mul.li~~                                                          | ❓   |              |
| 🟢     | multimob.be                                                         | 🇩🇪   | ✅           |
| 🔴     | my-chat.dev2.4k.com.ua                                              | 🇺🇦   |              |
| 🔴     | my.ngn.cloudns.asia                                                 | 🇵🇰   |              |
| ❌     | ~~mychat.name~~                                                     | ❓   |              |
| 🟢     | mycrobase.de                                                        | 🇩🇪   | 🔒           |
| 🟢     | mydebian.de                                                         | 🇩🇪   | 🔒           |
| 🟢     | myesmart.net                                                        | 🇫🇷   | ✅           |
| 🟡     | mzjtechnology.com                                                   | 🇺🇸   |              |
| 🔴     | n0g.at                                                              | 🇩🇪   |              |
| ❌     | ~~n3xtcloud.ddnss.de~~                                              | ❓   |              |
| 🟢     | na-vcse-01.ivision.com                                              | 🇺🇸   | ✅           |
| 🔴     | nadajnik.org                                                        | 🇵🇱   |              |
| 🟢     | narfation.org                                                       | 🇩🇪   | ✅           |
| ❌     | ~~naschuf.de~~                                                      | ❓   |              |
| 🔴     | nataraj.su                                                          | 🇺🇿   |              |
| ❌     | ~~nazileaks.eu~~                                                    | ❓   |              |
| 🟢     | nb2.psifaktor.ru                                                    | 🇷🇺   | ✅           |
| 🔴     | nbios.net                                                           | 🇮🇹   |              |
| 🔴     | nblock.org                                                          | 🇩🇪   |              |
| 🔴     | neboola.de                                                          | 🇩🇪   |              |
| ❌     | ~~nejatngo.net~~                                                    | ❓   |              |
| 🟢     | neko.im                                                             | 🇺🇸   | 🔒           |
| 🟢     | nekopo.lis.moe                                                      | 🇩🇪   | 🔒           |
| 🟢     | neonxp.ru                                                           | 🇷🇺   | ✅           |
| 🔴     | nerd-residenz.de                                                    | 🇳🇱   |              |
| 🟢     | nerdculture.de                                                      | 🇩🇪   | ✅           |
| 🟢     | nerdica.net                                                         | 🇩🇪   | ✅           |
| 🟢     | nerdpol.ch                                                          | 🇩🇪   | ✅           |
| 🟢     | nerdwind.de                                                         | 🇩🇪   | ✅           |
| 🟢     | nessus.city                                                         | 🇺🇸   | 🔒           |
| 🟡     | net.nih.gov                                                         | ❓   |              |
| 🟢     | net80cupp.comtech.ncsu.edu                                          | 🇺🇸   | ✅           |
| 🟢     | netbk.de                                                            | 🇩🇪   | ✅           |
| 🔴     | netfg.net                                                           | 🇫🇷   |              |
| 🔴     | netlab.cz                                                           | 🇨🇿   |              |
| ❌     | ~~netlabwork.net~~                                                  | ❓   |              |
| ❌     | ~~netlabwork.us~~                                                   | ❓   |              |
| 🟡     | netwok.org                                                          | 🇨🇭   |              |
| 🟢     | network23.nl                                                        | 🇳🇱   | 🔒           |
| 🟢     | neurodivers.de                                                      | 🇩🇪   | ✅           |
| 🟢     | newan.net                                                           | 🇫🇷   | ✅           |
| 🟡     | ngaf.de                                                             | 🇫🇷   |              |
| 🟢     | ngportal.com                                                        | 🇦🇺   | 🔒           |
| 🟢     | nhcrossing.com                                                      | 🇺🇸   | 🔒           |
| 🟢     | nicfab.chat                                                         | 🇦🇹   | ✅           |
| 🟢     | nicholas-schwab.de                                                  | 🇩🇪   | 🔒           |
| 🟢     | nicoco.fr                                                           | 🇫🇷   | ✅           |
| 🔴     | nicode.net                                                          | 🇫🇷   |              |
| 🟢     | nicolosus.chat                                                      | 🇨🇦   | ✅           |
| 🔴     | niebegeg.net                                                        | 🇩🇪   |              |
| ❌     | ~~niel.site~~                                                       | ❓   |              |
| 🟢     | niemands.space                                                      | 🇵🇱   | ✅           |
| 🟢     | nigg.ir                                                             | 🇩🇪   | ✅           |
| 🟢     | nikel.me                                                            | 🇫🇷   | 🔒           |
| 🔴     | nils-zajac.de                                                       | 🇩🇪   |              |
| 🟢     | ninetailed.net                                                      | 🇬🇧   | 🔒           |
| 🟢     | nixnet.services                                                     | 🇫🇮   | ✅           |
| 🔴     | nixnet.xyz                                                          | 🇫🇮   |              |
| 🟢     | niyawe.de                                                           | 🇩🇪   | ✅           |
| 🟢     | njs.netlab.cz                                                       | 🇨🇿   | ✅           |
| 🟡     | nl.movim.eu                                                         | 🇩🇪   |              |
| 🟡     | nmd.so                                                              | 🇺🇸   |              |
| 🟢     | nmode.ca                                                            | 🇫🇮   | ✅           |
| ❌     | ~~no-bullchat.net~~                                                 | ❓   |              |
| ❌     | ~~no-icq.org~~                                                      | ❓   |              |
| ❌     | ~~noarchive.chat~~                                                  | ❓   |              |
| ❌     | ~~nologs.at~~                                                       | ❓   |              |
| 🔴     | nologs.club                                                         | 🇺🇸   |              |
| 🟢     | nomadicista.nz                                                      | 🇺🇸   | 🔒           |
| 🟢     | nomnom.im                                                           | 🇩🇪   | 🔒           |
| 🔴     | nomsis.de                                                           | 🇩🇪   |              |
| 🔴     | noob.quest                                                          | 🇺🇸   |              |
| 🔴     | noosphere.de                                                        | 🇩🇪   |              |
| 🟢     | norahamucska.com                                                    | 🇬🇧   | 🔒           |
| 🟢     | not-g.net                                                           | 🇮🇹   | 🔒           |
| 🔴     | not.unixporn.pro                                                    | 🇩🇪   |              |
| 🟢     | novoa.nagoya                                                        | 🇲🇽   | ✅           |
| 🟡     | nr18.space                                                          | 🇩🇪   |              |
| 🔴     | nsa.li                                                              | 🇩🇪   |              |
| ❌     | ~~nsdap.podlasie.pl~~                                               | ❓   |              |
| 🟡     | nsfw.movim.eu                                                       | 🇩🇪   |              |
| 🟢     | nuage.me                                                            | 🇩🇪   | 🔒           |
| 🔴     | nubecita.biz                                                        | 🇲🇽   |              |
| 🔴     | nubecula.org                                                        | 🇩🇪   |              |
| ⏳     | nuegia.net                                                          | 🇺🇸   |              |
| 🟢     | nulled.im                                                           | 🇩🇪   | ✅           |
| 🔴     | nullmatrix.net                                                      | 🇩🇪   |              |
| 🟢     | nullspace.fr                                                        | 🇫🇷   | 🔒           |
| 🟢     | nuxian.ch                                                           | 🇫🇷   | 🔒           |
| 🟢     | nvnet.cz                                                            | 🇨🇿   | 🔒           |
| 🟢     | nya-nya.com                                                         | 🇯🇵   | ✅           |
| 🔴     | ob-it.de                                                            | 🇩🇪   |              |
| ❌     | ~~obsidian.tranquilitylane.de~~                                     | ❓   |              |
| ❌     | ~~ochtendrood.nl~~                                                  | ❓   |              |
| 🟢     | odin.ws                                                             | 🇨🇦   | ✅           |
| 🟢     | of1.kongregate.com                                                  | 🇺🇸   | 🔒           |
| 🟢     | og.im                                                               | 🇩🇪   | ✅           |
| 🔴     | okaris.de                                                           | 🇩🇪   |              |
| ❌     | ~~olddot.net~~                                                      | ❓   |              |
| 🟢     | olomono.de                                                          | 🇩🇪   | ✅           |
| 🟢     | olunu.net                                                           | 🇫🇮   | 🔒           |
| 🟡     | omaera.org                                                          | 🇳🇱   |              |
| 🔴     | omemo.me                                                            | 🇺🇸   |              |
| 🔴     | omemo.ooo                                                           | 🇨🇦   |              |
| ❌     | ~~omemox.de~~                                                       | ❓   |              |
| 🟢     | omfa.de                                                             | 🇩🇪   | 🔒           |
| 🟢     | omg.lol                                                             | 🇺🇸   | 🔒           |
| 🟢     | omgsrsly.net                                                        | 🇩🇪   | ✅           |
| 🔴     | onderka.com                                                         | 🇩🇪   |              |
| 🟡     | one.profiweb.biz                                                    | 🇫🇷   |              |
| 🟢     | ontomars.spacetechnology.net                                        | 🇩🇪   | 🔒           |
| ❌     | ~~ontossh.gq~~                                                      | ❓   |              |
| 🔴     | openalgeria.org                                                     | 🇫🇮   |              |
| ❌     | ~~openfire01.tdis.sk~~                                              | ❓   |              |
| 🟢     | openim.de                                                           | 🇩🇪   | ✅           |
| 🟢     | openim.eu                                                           | 🇩🇪   | ✅           |
| 🟢     | openim.nl                                                           | 🇩🇪   | ✅           |
| ❌     | ~~openjabber.org~~                                                  | ❓   |              |
| ❌     | ~~openrandomsolutions.org~~                                         | ❓   |              |
| 🔴     | openvoipalliance.org                                                | 🇺🇸   |              |
| ❌     | ~~openxmpp.org~~                                                    | ❓   |              |
| 🟢     | opgsff.info                                                         | 🇷🇺   | 🔒           |
| 🟢     | ops.jmp.chat                                                        | 🇨🇦   | 🔒           |
| 🟢     | orlives.de                                                          | 🇩🇪   | 🔒           |
| 🟢     | orz.chat                                                            | 🇨🇦   | ✅           |
| 🔴     | os.vu                                                               | 🇨🇦   |              |
| 🔴     | oss-it.ru                                                           | 🇨🇭   |              |
| 🟢     | ossguy.com                                                          | 🇨🇦   | 🔒           |
| 🟢     | ott.net                                                             | 🇨🇭   | 🔒           |
| 🟢     | outlet.cx                                                           | 🇷🇺   | ✅           |
| 🟢     | owncloud.smart-kvm.com                                              | 🇩🇪   | 🔒           |
| 🟢     | ozg.ca                                                              | 🇨🇦   | 🔒           |
| 🟡     | p2.siacs.eu                                                         | 🇩🇪   |              |
| 🟢     | pad7.net                                                            | 🇩🇪   | ✅           |
| 🟢     | pade.chat                                                           | 🇨🇭   | 🔒           |
| 🟢     | page.by                                                             | 🇳🇱   | 🔒           |
| 🟢     | paiges.net                                                          | 🇯🇵   | ✅           |
| 🟢     | pain.agency                                                         | 🇺🇸   | ✅           |
| ❌     | ~~paizuri.fans~~                                                    | ❓   |              |
| ❌     | ~~paja.lol~~                                                        | ❓   |              |
| 🟢     | palaver.im                                                          | 🇩🇪   | ✅           |
| 🔴     | pants-on.net                                                        | 🇮🇪   |              |
| 🟢     | parag.rs                                                            | 🇩🇪   | 🔒           |
| ❌     | ~~paranoici.org~~                                                   | ❓   |              |
| 🟢     | paranoid.network                                                    | 🇩🇪   | ✅           |
| 🔴     | paranoid.scarab.name                                                | 🇱🇻   |              |
| ❌     | ~~parikh.im~~                                                       | ❓   |              |
| 🟢     | parleur.net                                                         | 🇨🇦   | ✅           |
| ❌     | ~~parloteo.es~~                                                     | ❓   |              |
| 🟢     | parsleygardens.net                                                  | 🇸🇬   | 🔒           |
| 🟢     | pasero.net                                                          | 🇯🇵   | ✅           |
| 🟢     | pasta.brocolis.party                                                | 🇩🇪   | 🔒           |
| ❌     | ~~patchcord.be~~                                                    | ❓   |              |
| 🟢     | patrick-hanft.de                                                    | 🇩🇪   | ✅           |
| 🟢     | paulchevalier.org                                                   | 🇺🇸   | 🔒           |
| 🟢     | paxjulia.org                                                        | 🇵🇹   | ✅           |
| 🟢     | pbx01.primeline.cloud                                               | 🇩🇪   | 🔒           |
| 🔴     | pcboot.pl                                                           | 🇨🇦   |              |
| 🟢     | pdlkrft.eu                                                          | 🇩🇰   | ✅           |
| ❌     | ~~penpalafrica.com~~                                                | ❓   |              |
| 🔴     | pentagon.im                                                         | 🇺🇸   |              |
| 🟢     | pepta.net                                                           | 🇫🇷   | 🔒           |
| 🟢     | peripheria.org                                                      | 🇫🇷   | ✅           |
| 🟢     | petrovitsch.at                                                      | 🇩🇪   | 🔒           |
| 🔴     | pfefferle.online                                                    | 🇳🇱   |              |
| 🔴     | pfluegi.ch                                                          | 🇩🇪   |              |
| 🟢     | pge.ring0.de                                                        | 🇩🇪   | ✅           |
| 🔴     | phd.petrolink.net                                                   | 🇺🇸   |              |
| 🟢     | philippberger.de                                                    | 🇩🇪   | ✅           |
| 🔴     | photon.secretwafflelabs.com                                         | 🇺🇸   |              |
| 🟢     | phpbp.de                                                            | 🇩🇪   | 🔒           |
| 🟢     | phpeople.de                                                         | 🇺🇸   | ✅           |
| ❌     | ~~phreedom.tk~~                                                     | ❓   |              |
| 🟢     | phrozen.org                                                         | 🇩🇪   | 🔒           |
| 🟢     | phun.club                                                           | 🇺🇸   | ✅           |
| 🔴     | pickle.monster                                                      | 🇺🇸   |              |
| 🟢     | pidgin.im                                                           | 🇺🇸   | 🔒           |
| 🟢     | pidginchat.com                                                      | 🇺🇸   | 🔒           |
| ❌     | ~~pigh.ddnss.org~~                                                  | ❓   |              |
| 🟢     | pimux.de                                                            | 🇩🇪   | ✅           |
| 🔴     | pinecabin.net                                                       | 🇺🇸   |              |
| 🟢     | pingupod.de                                                         | 🇩🇪   | ✅           |
| 🟢     | pisscord.whinge.town                                                | 🇺🇸   | 🔒           |
| 🟢     | pix-art.de                                                          | 🇩🇪   | ✅           |
| ❌     | ~~pixelgewitter.de~~                                                | ❓   |              |
| 🟡     | pixelpaper.org                                                      | 🇩🇪   |              |
| 🔴     | plainscapital.com                                                   | 🇺🇸   |              |
| 🟢     | plainview.se                                                        | 🇳🇱   | 🔒           |
| 🟢     | plantroon.com                                                       | 🇩🇪   | ✅           |
| 🟢     | plassmann.biz                                                       | 🇳🇱   | 🔒           |
| 🔴     | plus.st                                                             | 🇩🇪   |              |
| 🟢     | plutex.org                                                          | 🇩🇪   | 🔒           |
| 🔴     | pnp.ac.id                                                           | 🇮🇩   |              |
| 🟢     | poc.securepath.es                                                   | 🇫🇷   | 🔒           |
| 🟡     | pod.chinwag.im                                                      | 🇦🇺   |              |
| 🟢     | poddery.com                                                         | 🇩🇪   | ✅           |
| 🟡     | poez.io                                                             | 🇫🇷   |              |
| 🔴     | pointless.net                                                       | 🇬🇧   |              |
| 🟡     | pokedex.glucas.fr                                                   | 🇫🇷   |              |
| 🟢     | polinet.de                                                          | 🇩🇪   | ✅           |
| 🟢     | poll.im                                                             | 🇩🇪   | ✅           |
| 🔴     | polonkai.eu                                                         | 🇩🇪   |              |
| 🟢     | polzi.net                                                           | 🇪🇪   | 🔒           |
| 🟢     | popps.org                                                           | 🇩🇪   | 🔒           |
| 🟢     | poridge.club                                                        | 🇩🇪   | ✅           |
| 🟢     | portal.taxidigital.net                                              | 🇺🇸   | ✅           |
| 🔴     | possum.city                                                         | 🇫🇷   |              |
| 🟢     | postblue.info                                                       | 🇩🇪   | ✅           |
| 🔴     | posteo.ch                                                           | 🇩🇪   |              |
| 🟢     | potato.mx                                                           | 🇫🇮   | ✅           |
| 🟢     | pouet.ovh                                                           | 🇩🇪   | 🔒           |
| 🟢     | ppmx.org                                                            | 🇩🇪   | ✅           |
| ❌     | ~~pqcservice.org~~                                                  | ❓   |              |
| ❌     | ~~pr1nt.xyz~~                                                       | ❓   |              |
| 🟢     | pragmatic-kernel.fr                                                 | 🇫🇷   | ✅           |
| 🔴     | praschnig.com                                                       | 🇩🇪   |              |
| 🟢     | praten.intranet.doccheck.ag                                         | 🇩🇪   | 🔒           |
| 🟢     | pressenter.com.ar                                                   | 🇺🇸   | ✅           |
| 🟢     | primis.org                                                          | 🇺🇸   | ✅           |
| 🟢     | priv.vc                                                             | 🇸🇪   | ✅           |
| 🔴     | privacypolicy.fyi                                                   | 🇺🇸   |              |
| 🟢     | project.im                                                          | 🇫🇷   | ✅           |
| 🟢     | projectsegfau.lt                                                    | 🇩🇪   | ✅           |
| 🟢     | projer.in                                                           | 🇩🇪   | 🔒           |
| ❌     | ~~prolinos.de~~                                                     | ❓   |              |
| ❌     | ~~pronu.duckdns.org~~                                               | ❓   |              |
| 🔴     | prophet.fun                                                         | 🇨🇦   |              |
| ❌     | ~~pros-qa2.tk~~                                                     | ❓   |              |
| ❌     | ~~prosfbsd.tk~~                                                     | ❓   |              |
| ❌     | ~~prosody.bocc.de~~                                                 | ❓   |              |
| 🔴     | prosody.dev-factory.de                                              | 🇩🇪   |              |
| 🟢     | prosody.im                                                          | 🇬🇧   | 🔒           |
| 🟡     | prosody.xmpp.is                                                     | 🇺🇸   |              |
| ❌     | ~~prosody1.tk~~                                                     | ❓   |              |
| ❌     | ~~prosody2.tk~~                                                     | ❓   |              |
| 🟢     | prospace.cc                                                         | 🇿🇦   | 🔒           |
| 🔴     | proton.pyradonis.org                                                | 🇩🇪   |              |
| ❌     | ~~protonxmpp.ch~~                                                   | ❓   |              |
| 🟡     | proxy.jabber.cat                                                    | 🇩🇪   |              |
| 🟡     | proxy.jabber.ru                                                     | 🇩🇪   |              |
| 🔴     | proyectozero.org                                                    | 🇨🇦   |              |
| 🔴     | prv.st                                                              | 🇺🇸   |              |
| 🔴     | pseudocyber.com                                                     | 🇺🇸   |              |
| 🟢     | psifactor.pl                                                        | 🇩🇪   | ✅           |
| 🟢     | ptitgnu.be                                                          | 🇧🇪   | 🔒           |
| ❌     | ~~pub.k7m.de~~                                                      | ❓   |              |
| 🟢     | pube.tk                                                             | 🇱🇻   | 🔒           |
| 🟢     | public.enpas.org                                                    | 🇩🇪   | 🔒           |
| 🟡     | pubsub.ad5ey.net                                                    | 🇺🇸   |              |
| 🟡     | pubsub.jabb.im                                                      | 🇨🇿   |              |
| 🟡     | pubsub.jappix.com                                                   | 🇩🇪   |              |
| 🟡     | pubsub.movim.eu                                                     | 🇩🇪   |              |
| 🟡     | pubsub.sucksass.de                                                  | 🇩🇪   |              |
| 🟢     | puck.moe                                                            | 🇩🇪   | ✅           |
| 🟢     | puffyan.us                                                          | 🇺🇸   | ✅           |
| 🟢     | puleglot.ru                                                         | 🇳🇱   | 🔒           |
| 🟢     | pullbit.gr                                                          | 🇬🇷   | ✅           |
| ❌     | ~~punkpanda.live~~                                                  | ❓   |              |
| 🟡     | push.siacs.eu                                                       | 🇩🇪   |              |
| 🔴     | push.starface.de                                                    | 🇩🇪   |              |
| ❌     | ~~putin.chat~~                                                      | ❓   |              |
| 🟢     | pwned.life                                                          | 🇩🇪   | ✅           |
| ❌     | ~~pwr.link~~                                                        | ❓   |              |
| 🟢     | python.03labs.com                                                   | 🇨🇦   | 🔒           |
| 🔴     | quarteredcircle.net                                                 | 🇺🇸   |              |
| 🟢     | queer-spark.org                                                     | 🇸🇪   | 🔒           |
| 🟢     | queued.net                                                          | 🇺🇸   | ✅           |
| 🟢     | quicksy.im                                                          | 🇩🇪   | ✅           |
| 🔴     | qwertziop.de                                                        | 🇩🇪   |              |
| 🟢     | qwik.space                                                          | 🇸🇪   | 🔒           |
| 🟢     | raccoon.army                                                        | 🇺🇸   | ✅           |
| ❌     | ~~radiosyculturalibre.com.ar~~                                      | ❓   |              |
| 🔴     | radiz.nl                                                            | 🇳🇱   |              |
| 🔴     | radu.space                                                          | 🇷🇴   |              |
| 🟢     | raghavgururajan.name                                                | 🇩🇪   | ✅           |
| 🟢     | rahix.de                                                            | 🇩🇪   | 🔒           |
| ❌     | ~~rajabi.ca~~                                                       | ❓   |              |
| 🟢     | rampro.de                                                           | 🇩🇪   | ✅           |
| 🟢     | randale.org                                                         | 🇩🇪   | ✅           |
| 🟢     | random.freemyip.com                                                 | 🇮🇹   | 🔒           |
| 🟡     | randomchat.jabberfr.org                                             | 🇫🇷   |              |
| ❌     | ~~rant.foo~~                                                        | ❓   |              |
| 🔴     | rany.eu.org                                                         | 🇨🇦   |              |
| 🔴     | ratni.v4v.be                                                        | 🇫🇷   |              |
| 🟢     | rawmem.de                                                           | 🇫🇷   | ✅           |
| 🟢     | raymagini.de                                                        | 🇩🇪   | ✅           |
| ❌     | ~~rded.nl~~                                                         | ❓   |              |
| 🟢     | realtime.inindca.com                                                | 🇺🇸   | ✅           |
| 🟡     | reboot.org.au                                                       | 🇦🇺   |              |
| ❌     | ~~recaptu.re~~                                                      | ❓   |              |
| 🟢     | redcryp.com                                                         | 🇪🇸   | ✅           |
| 🟢     | redlibre.es                                                         | 🇫🇮   | ✅           |
| 🔴     | relaychat.eu                                                        | 🇩🇪   |              |
| 🟢     | renntwiesau.de                                                      | 🇩🇪   | ✅           |
| 🟢     | republikorp.app                                                     | 🇮🇩   | 🔒           |
| ❌     | ~~resistentiam.org~~                                                | ❓   |              |
| 🟢     | returntothe.net                                                     | 🇩🇪   | ✅           |
| 🟢     | revreso.de                                                          | 🇩🇪   | ✅           |
| 🟢     | rfa.cz                                                              | 🇨🇿   | ✅           |
| 🟡     | rfly.org                                                            | 🇷🇺   |              |
| 🟢     | rhansen.org                                                         | 🇺🇸   | 🔒           |
| 🟢     | riccardi.pro                                                        | 🇫🇷   | ✅           |
| 🟢     | rimkus.it                                                           | 🇩🇪   | ✅           |
| 🔴     | riotcat.org                                                         | 🇩🇪   |              |
| 🔴     | riseup.net                                                          | 🇺🇸   |              |
| 🔴     | riva.capital                                                        | 🇩🇪   |              |
| 🟢     | rmodak.in                                                           | 🇺🇸   | ✅           |
| 🟢     | roanapur.de                                                         | 🇩🇪   | ✅           |
| 🟢     | roelof.info                                                         | 🇳🇱   | 🔒           |
| 🔴     | rofl.im                                                             | 🇷🇺   |              |
| 🔴     | rohland-home.de                                                     | 🇩🇪   |              |
| 🟢     | ronnas.de                                                           | 🇩🇪   | ✅           |
| ❌     | ~~rooms.blah.im~~                                                   | ❓   |              |
| 🟡     | rooms.chinwag.im                                                    | 🇦🇺   |              |
| 🟢     | rootnix.de                                                          | 🇩🇪   | 🔒           |
| 🟢     | rose-intech.de                                                      | 🇩🇪   | ✅           |
| 🟡     | rosenzweig.io                                                       | 🇨🇦   |              |
| 🔴     | roteserver.de                                                       | 🇩🇪   |              |
| 🔴     | rotten.network                                                      | 🇨🇦   |              |
| 🟢     | rows.im                                                             | 🇺🇸   | ✅           |
| 🟢     | rt.mektoube.fr                                                      | 🇫🇷   | 🔒           |
| 🟢     | rtr.newstar.ru                                                      | 🇷🇺   | ✅           |
| 🟢     | rust-bs.de                                                          | 🇩🇪   | 🔒           |
| ❌     | ~~s0s.mobi~~                                                        | ❓   |              |
| 🔴     | s2s.biz                                                             | 🇮🇳   |              |
| 🟢     | s3m.it                                                              | 🇩🇪   | 🔒           |
| 🟢     | s3miclassical.com                                                   | 🇺🇸   | ✅           |
| 🔴     | saidgarcia.com                                                      | 🇺🇸   |              |
| 🟡     | salas.suchat.org                                                    | 🇫🇮   |              |
| 🟢     | sales.starface-cloud.com                                            | 🇩🇪   | 🔒           |
| 🟢     | saliez.be                                                           | 🇧🇪   | 🔒           |
| 🟢     | salscheider-online.de                                               | 🇩🇪   | 🔒           |
| ❌     | ~~samchance.xyz~~                                                   | ❓   |              |
| 🟢     | samir.re                                                            | 🇫🇷   | 🔒           |
| 🟢     | samwhited.com                                                       | 🇩🇪   | ✅           |
| 🟢     | sandycat.info                                                       | 🇳🇱   | 🔒           |
| 🔴     | santuy.info                                                         | 🇸🇬   |              |
| 🔴     | saphie.eu                                                           | 🇫🇷   |              |
| ❌     | ~~satisprivacy.org~~                                                | ❓   |              |
| 🔴     | sattel.cloud                                                        | 🇩🇪   |              |
| 🔴     | sattel.name                                                         | 🇩🇪   |              |
| ❌     | ~~saumetcloud.ddns.net~~                                            | ❓   |              |
| ❌     | ~~savali.me~~                                                       | ❓   |              |
| 🟢     | savekb.de                                                           | 🇩🇪   | 🔒           |
| 🔴     | savemy.name                                                         | 🇩🇪   |              |
| 🟢     | sbs-braungardt.de                                                   | 🇩🇪   | ✅           |
| 🟢     | schafweide.org                                                      | 🇩🇪   | 🔒           |
| 🔴     | schloemp.me                                                         | 🇩🇪   |              |
| 🔴     | schoeffmann.info                                                    | 🇩🇪   |              |
| 🟢     | schoelhorn.eu                                                       | 🇩🇪   | 🔒           |
| 🟢     | schoenhaber.de                                                      | 🇩🇪   | 🔒           |
| 🟢     | schokokeks.org                                                      | 🇩🇪   | 🔒           |
| 🔴     | scholz.dk                                                           | 🇩🇪   |              |
| 🟢     | scholzbande.de                                                      | 🇫🇷   | ✅           |
| 🟢     | schuerz.at                                                          | 🇩🇪   | 🔒           |
| 🟢     | schupen.net                                                         | 🇧🇬   | 🔒           |
| ❌     | ~~schwatzi.de~~                                                     | ❓   |              |
| 🟢     | schwend.us                                                          | 🇺🇸   | 🔒           |
| 🔴     | sdktesttool.softphone.com                                           | 🇺🇸   |              |
| 🔴     | seang.win                                                           | 🇨🇦   |              |
| 🔴     | search.jabbercat.org                                                | 🇩🇪   |              |
| 🟢     | sebijk.net                                                          | 🇩🇪   | ✅           |
| 🔴     | secret.me                                                           | 🇦🇪   |              |
| 🟢     | secure.net.im                                                       | 🇩🇪   | 🔒           |
| 🔴     | securechat.ru                                                       | 🇷🇺   |              |
| 🔴     | securechat.su                                                       | 🇷🇺   |              |
| 🟢     | seditioni.de                                                        | 🇩🇪   | ✅           |
| 🔴     | seednode.ddns.net                                                   | 🇧🇬   |              |
| 🟢     | seite3.net                                                          | 🇩🇪   | ✅           |
| ❌     | ~~seltsames.jsxc.ch~~                                               | ❓   |              |
| 🟢     | senkals.one                                                         | 🇷🇴   | 🔒           |
| 🟢     | sergiodj.net                                                        | 🇩🇪   | 🔒           |
| 🟢     | sermotec.at                                                         | 🇩🇪   | 🔒           |
| 🟢     | service51.comerachain.com                                           | 🇮🇪   | ✅           |
| 🟢     | servisfarm.com                                                      | 🇷🇺   | ✅           |
| 🔴     | setho.org                                                           | 🇩🇪   |              |
| 🟢     | sew-eurodrive.de                                                    | 🇩🇪   | 🔒           |
| 🔴     | shad0w.io                                                           | 🇩🇪   |              |
| 🟢     | shad0w.la                                                           | 🇩🇪   | ✅           |
| 🟢     | shad0w.ru                                                           | 🇩🇪   | ✅           |
| ❌     | ~~shadow.pm~~                                                       | ❓   |              |
| 🟢     | shadowice.org                                                       | 🇫🇮   | 🔒           |
| 🔴     | shalture.org                                                        | 🇫🇷   |              |
| ❌     | ~~shangryla.net~~                                                   | ❓   |              |
| ❌     | ~~sharezen.de~~                                                     | ❓   |              |
| 🔴     | shelltalk.net                                                       | 🇺🇸   |              |
| 🟢     | showalters.net                                                      | 🇺🇸   | 🔒           |
| 🟢     | shreddox.eu                                                         | 🇩🇪   | ✅           |
| ❌     | ~~shub.es~~                                                         | ❓   |              |
| 🔴     | si.treeresources.mo                                                 | 🇸🇬   |              |
| 🟢     | sicherha.de                                                         | 🇩🇪   | 🔒           |
| 🔴     | sicker.bayern                                                       | 🇩🇪   |              |
| 🔴     | sicklabs.org                                                        | 🇩🇪   |              |
| 🟢     | sieber.systems                                                      | 🇩🇪   | 🔒           |
| 🔴     | sigil.tk                                                            | 🇳🇱   |              |
| ❌     | ~~silenceghosts.site~~                                              | ❓   |              |
| 🟢     | simfox.de                                                           | 🇩🇪   | ✅           |
| ❌     | ~~simidea.com.ar~~                                                  | ❓   |              |
| 🟡     | simoja.de                                                           | 🇩🇪   |              |
| 🔴     | simplewire.de                                                       | 🇩🇪   |              |
| 🟢     | sindominio.net                                                      | 🇩🇪   | 🔒           |
| 🟢     | singpolyma.net                                                      | 🇨🇦   | 🔒           |
| 🟡     | sip.cheogram.com                                                    | 🇨🇦   |              |
| 🔴     | sip.uc.connected.fi                                                 | 🇫🇮   |              |
| 🟢     | sipnet.ru                                                           | 🇷🇺   | 🔒           |
| 🔴     | sirboi.com                                                          | 🇺🇸   |              |
| 🔴     | sitall.com                                                          | 🇷🇺   |              |
| 🟢     | sitedethib.com                                                      | 🇫🇷   | 🔒           |
| 🔴     | siteremote.net                                                      | 🇩🇪   |              |
| ❌     | ~~sj.ms~~                                                           | ❓   |              |
| 🟢     | sjaeger.com                                                         | 🇩🇪   | 🔒           |
| ❌     | ~~skillissue.dk~~                                                   | ❓   |              |
| 🔴     | skni.umcs.pl                                                        | 🇵🇱   |              |
| ❌     | ~~skobov.tk~~                                                       | ❓   |              |
| 🟢     | skorpil.cz                                                          | 🇨🇿   | ✅           |
| 🟢     | skriniar.de                                                         | 🇩🇪   | ✅           |
| 🟡     | skweez.net                                                          | 🇩🇪   |              |
| ❌     | ~~skyclub.nz~~                                                      | ❓   |              |
| 🟢     | skyeto.com                                                          | 🇩🇪   | 🔒           |
| 🟢     | skyforge.at                                                         | 🇩🇪   | 🔒           |
| 🔴     | skynetcloud.site                                                    | 🇦🇩   |              |
| ❌     | ~~skynetcloud.tk~~                                                  | ❓   |              |
| 🟡     | skype.jabbim.com                                                    | 🇨🇿   |              |
| 🟡     | skype.moobi.jabbercity.ru                                           | 🇷🇺   |              |
| 🟡     | skyshanty.xyz                                                       | 🇺🇸   |              |
| ❌     | ~~slaanesh.org~~                                                    | ❓   |              |
| 🟢     | sleeping.town                                                       | 🇺🇸   | 🔒           |
| 🔴     | slickriver.net                                                      | 🇺🇸   |              |
| 🟢     | slidge.im                                                           | 🇩🇪   | 🔒           |
| 🟢     | slightlyepic.org                                                    | 🇺🇸   | 🔒           |
| 🔴     | slzii.com                                                           | 🇫🇮   |              |
| ❌     | ~~slzji.com~~                                                       | ❓   |              |
| 🟢     | smm.kyiv.ua                                                         | 🇫🇮   | ✅           |
| 🟢     | smmchat.com                                                         | 🇳🇱   | 🔒           |
| ❌     | ~~sms.xoraxiom.com~~                                                | ❓   |              |
| 🟡     | smtp.cheogram.com                                                   | 🇨🇦   |              |
| 🔴     | snacki.ca                                                           | 🇨🇦   |              |
| 🟡     | snikket.chat                                                        | 🇩🇪   |              |
| 🟢     | snikket.de                                                          | 🇩🇪   | ✅           |
| ❌     | ~~snikket.eu~~                                                      | ❓   |              |
| ❌     | ~~snowden.su~~                                                      | ❓   |              |
| 🟢     | snug.moe                                                            | 🇦🇹   | ✅           |
| 🟡     | social.macaw.me                                                     | 🇫🇷   |              |
| 🟢     | socially.drinkingatmy.computer                                      | 🇺🇸   | ✅           |
| 🟢     | sok.ai                                                              | 🇩🇪   | ✅           |
| 🟢     | sol-3.net                                                           | 🇩🇪   | ✅           |
| ❌     | ~~soldupe.im~~                                                      | ❓   |              |
| 🟢     | sologoc.com                                                         | 🇩🇪   | 🔒           |
| 🔴     | sology.eu                                                           | 🇩🇪   |              |
| ❌     | ~~solusipulsa.com~~                                                 | ❓   |              |
| ❌     | ~~somestuff.org.ru~~                                                | ❓   |              |
| 🟢     | sommer-familie.eu                                                   | 🇩🇪   | ✅           |
| 🟡     | sowas-it.de                                                         | 🇩🇪   |              |
| 🟢     | soy.se                                                              | 🇫🇮   | ✅           |
| 🟢     | spaceboyz.net                                                       | 🇫🇮   | 🔒           |
| ❌     | ~~spacecowboy.cc~~                                                  | ❓   |              |
| 🔴     | spacekookie.de                                                      | 🇨🇦   |              |
| ❌     | ~~sparkles.ooo~~                                                    | ❓   |              |
| ❌     | ~~spartan.dyndns-ip.com~~                                           | ❓   |              |
| 🔴     | spartanroadside.com                                                 | 🇺🇸   |              |
| 🟢     | spheerys.fr                                                         | 🇨🇭   | 🔒           |
| 🟡     | spindle.queued.net                                                  | 🇺🇸   |              |
| 🔴     | spot0.net                                                           | ❓   |              |
| 🟢     | spt.aq                                                              | 🇺🇸   | ✅           |
| 🟢     | sputnick.de                                                         | 🇩🇪   | ✅           |
| 🟢     | sqli.io                                                             | 🇩🇪   | ✅           |
| 🟢     | squeet.me                                                           | 🇩🇪   | 🔒           |
| ❌     | ~~squidchat.me~~                                                    | ❓   |              |
| 🟢     | ssji.net                                                            | 🇫🇷   | 🔒           |
| 🟢     | ssljabber.teamserver.at                                             | 🇦🇹   | 🔒           |
| 🔴     | sspaeth.de                                                          | 🇩🇪   |              |
| 🟢     | ssweeny.net                                                         | 🇺🇸   | 🔒           |
| 🟢     | staf.best                                                           | 🇫🇷   | ✅           |
| ❌     | ~~staff.belwue.de~~                                                 | ❓   |              |
| 🟢     | stage.apicanet.com                                                  | 🇦🇿   | 🔒           |
| 🔴     | stagecluster.com                                                    | 🇩🇪   |              |
| 🔴     | staging.dragonflyapp.com.au                                         | 🇦🇺   |              |
| 🔴     | staging.predictika.com                                              | 🇺🇸   |              |
| 🟢     | stanza.im                                                           | 🇫🇷   | 🔒           |
| 🟢     | starbeamrainbowlabs.com                                             | 🇫🇷   | 🔒           |
| 🔴     | staszic.waw.pl                                                      | 🇵🇱   |              |
| 🔴     | stealthx.de                                                         | 🇩🇪   |              |
| ❌     | ~~stefgo.net~~                                                      | ❓   |              |
| 🟢     | steinmann.cx                                                        | 🇫🇮   | ✅           |
| 🔴     | steinzimmer.de                                                      | 🇩🇪   |              |
| 🟢     | step.im                                                             | 🇯🇵   | ✅           |
| 🔴     | stew.li                                                             | 🇺🇸   |              |
| 🟢     | stoecker.me                                                         | 🇩🇪   | 🔒           |
| 🟢     | strain.at                                                           | 🇩🇪   | 🔒           |
| 🟢     | stream.aldizexperttech.com                                          | 🇬🇧   | 🔒           |
| 🔴     | strong.pm                                                           | 🇺🇸   |              |
| ❌     | ~~stronzi.org~~                                                     | ❓   |              |
| 🟢     | sturmfest.org                                                       | 🇩🇪   | ✅           |
| 🔴     | stusta.de                                                           | 🇩🇪   |              |
| 🟢     | subdivi.de                                                          | 🇩🇪   | ✅           |
| 🔴     | subgeniuslabs.com                                                   | 🇺🇸   |              |
| 🟢     | subspace.im                                                         | 🇺🇸   | 🔒           |
| ❌     | ~~suburban.best~~                                                   | ❓   |              |
| 🟢     | suburban.me                                                         | 🇳🇱   | 🔒           |
| ❌     | ~~subvertising.org~~                                                | ❓   |              |
| 🔴     | subxnet.de                                                          | 🇩🇪   |              |
| 🟢     | suchat.org                                                          | 🇫🇮   | ✅           |
| 🟢     | sucksass.de                                                         | 🇩🇪   | ✅           |
| 🟢     | suhrob.org                                                          | 🇳🇱   | 🔒           |
| 🟢     | sunnycloc-test.m.in-app.io                                          | 🇮🇪   | 🔒           |
| 🔴     | sunshinegardens.org                                                 | 🇺🇸   |              |
| 🟢     | sure.im                                                             | 🇺🇸   | ✅           |
| 🟢     | sutulo.com                                                          | 🇺🇸   | 🔒           |
| 🟢     | sviech.de                                                           | 🇩🇪   | 🔒           |
| 🔴     | swingable.me                                                        | 🇬🇧   |              |
| 🔴     | swisschat.free-solutions.org                                        | 🇨🇭   |              |
| ❌     | ~~swlewis.com~~                                                     | ❓   |              |
| 🟢     | sylvie.moe                                                          | 🇩🇪   | ✅           |
| ❌     | ~~syn.rip~~                                                         | ❓   |              |
| 🟢     | synnefo.oscillate.gr                                                | 🇩🇪   | 🔒           |
| ❌     | ~~syntazia.org~~                                                    | ❓   |              |
| 🟢     | syping.de                                                           | 🇩🇪   | 🔒           |
| ❌     | ~~syriantalk.org~~                                                  | ❓   |              |
| 🟢     | syriatalk.info                                                      | 🇬🇧   | 🔒           |
| 🟢     | sysad.org                                                           | 🇫🇷   | ✅           |
| 🟢     | t-8ch.de                                                            | 🇩🇪   | 🔒           |
| 🟢     | tach.tclers.tk                                                      | 🇩🇪   | 🔒           |
| 🟢     | tagline.pt                                                          | 🇵🇹   | 🔒           |
| ❌     | ~~takechat.de~~                                                     | ❓   |              |
| 🟢     | talk.area49.net                                                     | 🇺🇸   | 🔒           |
| 🟢     | talk.de                                                             | 🇩🇪   | ✅           |
| 🟢     | talk.geistskrank.com                                                | 🇺🇸   | 🔒           |
| 🟡     | talk.planetjabber.de                                                | 🇩🇪   |              |
| 🔴     | talk.semua.de                                                       | 🇩🇪   |              |
| 🟢     | talk.srvfarm.net                                                    | 🇩🇪   | 🔒           |
| 🟢     | talk36.net                                                          | 🇩🇪   | 🔒           |
| 🟢     | tamytro.org                                                         | 🇫🇷   | ✅           |
| ❌     | ~~tangs.biz~~                                                       | ❓   |              |
| 🟢     | tante.cc                                                            | 🇩🇪   | 🔒           |
| 🟢     | tausys.de                                                           | 🇩🇪   | ✅           |
| 🟢     | tbaytel.sipcore.ca                                                  | 🇺🇸   | ✅           |
| ❌     | ~~tbisda.de~~                                                       | ❓   |              |
| 🟢     | tbspace.de                                                          | 🇩🇪   | 🔒           |
| 🔴     | tchat.teliway.com                                                   | 🇫🇷   |              |
| 🟢     | tchncs.de                                                           | 🇩🇪   | 🔒           |
| 🟢     | tdmaster-nn.ru                                                      | 🇷🇺   | ✅           |
| 🔴     | team-tyr.de                                                         | 🇩🇪   |              |
| 🟢     | tecnobrain.com                                                      | 🇩🇪   | ✅           |
| 🟢     | telekem.net                                                         | 🇫🇮   | ✅           |
| 🟢     | telepath.im                                                         | 🇵🇱   | ✅           |
| 🟢     | tenak.net                                                           | 🇩🇪   | 🔒           |
| 🟢     | teneon.de                                                           | 🇩🇪   | 🔒           |
| 🟢     | tengu.chat                                                          | 🇩🇪   | ✅           |
| 🔴     | test.louiz.org                                                      | 🇫🇷   |              |
| 🟡     | testald.dk                                                          | 🇩🇰   |              |
| 🟢     | thebluemarble.ru                                                    | 🇷🇺   | ✅           |
| 🔴     | thefreaks.club                                                      | 🇮🇸   |              |
| 🔴     | thejungle.cc                                                        | 🇨🇦   |              |
| 🟢     | themcgovern.net                                                     | 🇺🇸   | ✅           |
| 🔴     | therealblue.de                                                      | 🇩🇪   |              |
| 🔴     | thesecure.biz                                                       | 🇷🇺   |              |
| 🟢     | theta-sigma.de                                                      | 🇫🇷   | ✅           |
| 🟢     | thibland.net                                                        | 🇫🇷   | 🔒           |
| 🟡     | thing.net                                                           | 🇩🇪   |              |
| 🟡     | thinkindifferent.net                                                | 🇺🇸   |              |
| 🟢     | thoto.net                                                           | 🇩🇪   | ✅           |
| 🟢     | thz.synology.me                                                     | 🇩🇪   | ✅           |
| 🟢     | tigase.im                                                           | 🇺🇸   | ✅           |
| 🟢     | tigase.me                                                           | 🇺🇸   | 🔒           |
| 🟢     | tigase.org                                                          | 🇺🇸   | 🔒           |
| 🟢     | tigerhead.net                                                       | 🇩🇪   | 🔒           |
| 🟢     | tilde.green                                                         | 🇫🇷   | 🔒           |
| 🟢     | tintuc.de                                                           | 🇩🇪   | 🔒           |
| 🔴     | tiny-server.com                                                     | 🇨🇦   |              |
| 🟢     | tityos.eu                                                           | 🇩🇪   | 🔒           |
| 🔴     | tlercher.de                                                         | 🇩🇪   |              |
| 🔴     | tnbd.xyz                                                            | 🇨🇦   |              |
| 🟢     | toad.im                                                             | 🇩🇪   | ✅           |
| 🟢     | toastal.in.th                                                       | 🇹🇭   | ✅           |
| 🟢     | tobiaswiese.com                                                     | 🇩🇪   | 🔒           |
| ❌     | ~~tod.io~~                                                          | ❓   |              |
| 🟢     | togr.xyz                                                            | 🇩🇪   | 🔒           |
| 🟢     | toheine.net                                                         | 🇩🇪   | ✅           |
| 🔴     | toll.ml                                                             | 🇨🇦   |              |
| 🔴     | tomsip.com                                                          | 🇩🇪   |              |
| 🟢     | tondellier.com                                                      | 🇫🇷   | ✅           |
| 🟢     | tonekaboni.de                                                       | 🇩🇪   | ✅           |
| ❌     | ~~toofast.vip~~                                                     | ❓   |              |
| 🟢     | toofie.nl                                                           | 🇳🇱   | ✅           |
| ❌     | ~~toot.koeln~~                                                      | ❓   |              |
| ❌     | ~~topkek.cf~~                                                       | ❓   |              |
| 🟢     | totalueberwachung.de                                                | 🇩🇪   | 🔒           |
| 🟢     | tr4ck.net                                                           | 🇪🇸   | 🔒           |
| 🟢     | trashserver.net                                                     | 🇩🇪   | ✅           |
| ❌     | ~~trashsrv.de~~                                                     | ❓   |              |
| ❌     | ~~trava.lv~~                                                        | ❓   |              |
| 🔴     | treeblue.space                                                      | 🇰🇷   |              |
| 🟢     | tretas.org                                                          | 🇨🇦   | ✅           |
| 🔴     | triada.me                                                           | 🇨🇦   |              |
| 🔴     | troll.im                                                            | 🇷🇺   |              |
| ❌     | ~~trshnet.de~~                                                      | ❓   |              |
| 🟢     | truelite.it                                                         | 🇩🇪   | 🔒           |
| 🟢     | trung.fun                                                           | 🇻🇳   | ✅           |
| 🟢     | trxgiga.com                                                         | 🇸🇬   | 🔒           |
| 🟡     | tsal.ovh                                                            | 🇫🇷   |              |
| 🟢     | tsoy.me                                                             | 🇳🇱   | 🔒           |
| 🟢     | ttgsat.protime.de                                                   | 🇩🇪   | 🔒           |
| 🟢     | tu-darmstadt.de                                                     | 🇩🇪   | ✅           |
| 🔴     | tueftel-labor.de                                                    | 🇩🇪   |              |
| 🟢     | tulln.social                                                        | 🇩🇪   | ✅           |
| 🟢     | tururet.net                                                         | 🇩🇪   | ✅           |
| 🟢     | tuxli.ch                                                            | 🇨🇭   | 🔒           |
| 🔴     | tvikks-cloud.ru                                                     | 🇷🇺   |              |
| 🔴     | twattle.net                                                         | 🇩🇪   |              |
| 🟢     | txtng.eu                                                            | 🇩🇪   | 🔒           |
| 🟢     | ubuntu-jabber.de                                                    | 🇩🇪   | ✅           |
| 🟢     | ubuntu-jabber.net                                                   | 🇩🇪   | ✅           |
| 🔴     | uc.connected.fi                                                     | 🇫🇮   |              |
| 🟢     | uc.pbx.speakup-telecom.com                                          | 🇳🇱   | 🔒           |
| 🟢     | ucw.cz                                                              | 🇨🇿   | ✅           |
| ❌     | ~~ufolabs.im~~                                                      | ❓   |              |
| ❌     | ~~uhc.onl~~                                                         | ❓   |              |
| 🟢     | ulfmaier.de                                                         | 🇩🇪   | ✅           |
| 🟢     | ulminfo.fr                                                          | 🇫🇷   | ✅           |
| 🟢     | ulukai.org                                                          | 🇳🇱   | 🔒           |
| 🟢     | umbrellix.net                                                       | 🇨🇦   | 🔒           |
| 🟢     | ums-voznet.cwpanama.com                                             | 🇵🇦   | ✅           |
| 🟢     | ums.etb.com.co                                                      | 🇨🇴   | 🔒           |
| 🔴     | ums1s7.south.nextiva.im                                             | 🇺🇸   |              |
| ❌     | ~~umweltschutz.team~~                                               | ❓   |              |
| 🟢     | unboiled.info                                                       | 🇫🇷   | 🔒           |
| 🟢     | undeadcavity.com                                                    | 🇺🇸   | ✅           |
| 🔴     | under.net.pl                                                        | 🇵🇱   |              |
| 🟢     | unionium.org                                                        | 🇩🇪   | 🔒           |
| ❌     | ~~unionsale.info~~                                                  | ❓   |              |
| 🟢     | uniqsys.eu                                                          | 🇩🇪   | 🔒           |
| 🟢     | unison.at                                                           | 🇩🇪   | 🔒           |
| 🟢     | univers-libre.net                                                   | 🇫🇷   | 🔒           |
| 🟢     | universe.myftp.org                                                  | 🇩🇪   | 🔒           |
| 🟢     | unix.dog                                                            | 🇺🇸   | 🔒           |
| 🟢     | unixjerk.org                                                        | 🇺🇸   | ✅           |
| 🟡     | upload.yax.im                                                       | 🇩🇪   |              |
| ❌     | ~~upweb.im~~                                                        | ❓   |              |
| ❌     | ~~upweb.live~~                                                      | ❓   |              |
| ❌     | ~~upweb.me~~                                                        | ❓   |              |
| ❌     | ~~us.datavail.com~~                                                 | ❓   |              |
| ❌     | ~~uscc-np-network-lb-90abbe568e5a683c.elb.us-east-2.amazonaws.com~~ | ❓   |              |
| 🟢     | users2.beamdog.com                                                  | 🇺🇸   | 🔒           |
| 🔴     | userzap.de                                                          | 🇩🇪   |              |
| ❌     | ~~ut99superserver.club~~                                            | ❓   |              |
| 🟢     | uuxo.net                                                            | 🇩🇪   | ✅           |
| 🟢     | uwekunze.spdns.de                                                   | 🇩🇪   | ✅           |
| 🟢     | uwu.im                                                              | 🇩🇪   | ✅           |
| 🟢     | uxul.de                                                             | 🇩🇪   | 🔒           |
| 🔴     | v4v.be                                                              | 🇫🇷   |              |
| 🟢     | v542.ncsrv.de                                                       | 🇩🇪   | 🔒           |
| ❌     | ~~valhallagameplays.info~~                                          | ❓   |              |
| 🟢     | valsania.it                                                         | 🇮🇹   | 🔒           |
| 🟢     | van-emmerich.de                                                     | 🇩🇪   | ✅           |
| 🟢     | varriale.eu                                                         | 🇮🇹   | ✅           |
| ❌     | ~~varsanov.org~~                                                    | ❓   |              |
| 🟢     | vautee.de                                                           | 🇩🇪   | ✅           |
| 🔴     | veilance.org                                                        | 🇨🇦   |              |
| 🟢     | velik.wang                                                          | 🇸🇮   | ✅           |
| 🔴     | venable.com                                                         | 🇺🇸   |              |
| 🟢     | verdammung.org                                                      | 🇩🇪   | ✅           |
| 🟢     | verein4u.de                                                         | 🇩🇪   | 🔒           |
| 🔴     | vern.cc                                                             | 🇺🇸   |              |
| 🟢     | vidak.de                                                            | 🇩🇪   | ✅           |
| 🟢     | viitanen.xyz                                                        | 🇫🇮   | 🔒           |
| 🔴     | viktorlindberg.com                                                  | 🇫🇷   |              |
| 🟢     | vilarejo.pro.br                                                     | 🇫🇷   | ✅           |
| 🟢     | vimja.chat                                                          | 🇨🇭   | 🔒           |
| 🔴     | vipclub.pm                                                          | 🇺🇸   |              |
| 🔴     | virser.de                                                           | 🇩🇪   |              |
| 🔴     | vitor.guia.nom.br                                                   | 🇨🇦   |              |
| 🔴     | vivell.de                                                           | 🇩🇪   |              |
| ❌     | ~~vk3vkk.chat~~                                                     | ❓   |              |
| 🟢     | vnxs.de                                                             | 🇩🇪   | 🔒           |
| ❌     | ~~voice.jupitermon.de~~                                             | ❓   |              |
| 🟡     | voip.epios.eu                                                       | 🇳🇱   |              |
| 🟢     | voip.kreis-unna.de                                                  | 🇩🇪   | 🔒           |
| ❌     | ~~volatile.bz~~                                                     | ❓   |              |
| ❌     | ~~volksgemeinschaft.net~~                                           | ❓   |              |
| 🟢     | vop.li                                                              | 🇺🇸   | ✅           |
| 🔴     | vox.myddns.me                                                       | 🇺🇸   |              |
| 🟢     | vps.hommel-net.de                                                   | 🇩🇪   | ✅           |
| 🟡     | vps1nl.linuxoid.in                                                  | 🇳🇱   |              |
| 🟢     | vrcshop.com                                                         | 🇮🇩   | 🔒           |
| 🟢     | vsemasla.com                                                        | 🇷🇺   | 🔒           |
| 🔴     | vthadden.de                                                         | 🇩🇪   |              |
| 🟢     | vucica.net                                                          | 🇳🇱   | 🔒           |
| 🟢     | vulcano.cl                                                          | 🇨🇱   | 🔒           |
| 🟢     | vvvvvvaria.org                                                      | 🇳🇱   | 🔒           |
| 🔴     | vxempire.xyz                                                        | 🇳🇱   |              |
| 🟢     | w34you.de                                                           | 🇩🇪   | ✅           |
| 🟢     | w4eg.de                                                             | 🇩🇪   | 🔒           |
| 🟢     | w8e.de                                                              | 🇩🇪   | ✅           |
| 🔴     | waldhufe.de                                                         | 🇩🇪   |              |
| 🔴     | waldhufe.eu                                                         | 🇩🇪   |              |
| 🟢     | wallabag.hopto.org                                                  | 🇨🇭   | ✅           |
| 🟢     | weather.im                                                          | 🇺🇸   | 🔒           |
| ❌     | ~~web.t.be.chat~~                                                   | ❓   |              |
| 🟡     | web20.oemhost.net                                                   | 🇬🇧   |              |
| 🟢     | wehns.de                                                            | 🇩🇪   | 🔒           |
| 🟢     | weiss-home.de                                                       | 🇩🇪   | ✅           |
| 🟢     | weiss.in-berlin.de                                                  | 🇩🇪   | ✅           |
| 🔴     | wello-xmpp.hundredapps.co                                           | 🇨🇦   |              |
| 🟢     | werehub.org                                                         | 🇨🇿   | 🔒           |
| 🔴     | westchat.de                                                         | 🇩🇪   |              |
| 🟢     | wetdry.world                                                        | 🇺🇸   | ✅           |
| 🟢     | wgmd.de                                                             | 🇩🇪   | 🔒           |
| 🟢     | whanau.org                                                          | 🇳🇿   | 🔒           |
| 🔴     | whisp.me                                                            | 🇺🇸   |              |
| 🟢     | whiteout.link                                                       | 🇫🇮   | 🔒           |
| 🔴     | whitsup.eu                                                          | 🇩🇪   |              |
| 🟢     | whynothugo.nl                                                       | 🇳🇱   | ✅           |
| 🟢     | wielicki.name                                                       | 🇩🇪   | 🔒           |
| 🟢     | windfluechter.org                                                   | 🇩🇪   | ✅           |
| 🟢     | winkler.vision                                                      | 🇩🇪   | ✅           |
| 🔴     | winsapp.club                                                        | 🇨🇦   |              |
| 🟡     | wiuma.de                                                            | 🇩🇪   |              |
| 🔴     | wiuwiu.de                                                           | 🇨🇦   |              |
| ❌     | ~~wk3.org~~                                                         | ❓   |              |
| 🟢     | wolfram.ovh                                                         | 🇵🇱   | 🔒           |
| 🔴     | wolkenplanet.de                                                     | 🇩🇪   |              |
| 🟢     | woodpeckersnest.space                                               | 🇫🇷   | ✅           |
| 🟢     | worcesterdivers.org                                                 | 🇵🇱   | 🔒           |
| 🟢     | workhost.de                                                         | 🇩🇪   | 🔒           |
| 🟢     | worlio.com                                                          | 🇺🇸   | ✅           |
| 🟢     | wqwq.de                                                             | 🇩🇪   | 🔒           |
| ❌     | ~~wtf.onl~~                                                         | ❓   |              |
| 🔴     | wululu.de                                                           | 🇩🇪   |              |
| 🟢     | wwf.tl                                                              | 🇩🇪   | ✅           |
| 🔴     | wwff.tech                                                           | 🇺🇸   |              |
| 🟡     | www.draugr.de                                                       | 🇩🇪   |              |
| 🟡     | www.jabber.ru                                                       | 🇩🇪   |              |
| 🟡     | www.jabbim.cz                                                       | 🇨🇿   |              |
| 🔴     | www.starlab.cz                                                      | 🇨🇦   |              |
| 🟡     | www.xabber.com                                                      | 🇬🇧   |              |
| 🔴     | www.xmpp.jp                                                         | 🇨🇦   |              |
| 🟢     | wyrddreams.org                                                      | 🇬🇧   | 🔒           |
| 🟢     | wzyboy.org                                                          | 🇺🇸   | 🔒           |
| ❌     | ~~x-thrower.ru~~                                                    | ❓   |              |
| 🟡     | x.a3.pm                                                             | 🇫🇮   |              |
| 🔴     | x.autkin.net                                                        | 🇬🇧   |              |
| 🔴     | x.connected2.me                                                     | 🇬🇧   |              |
| 🟢     | x.juick.com                                                         | 🇳🇱   | 🔒           |
| 🔴     | x0.chat                                                             | 🇺🇸   |              |
| 🟢     | x0z.de                                                              | 🇩🇪   | ✅           |
| 🔴     | x4space.com                                                         | 🇩🇪   |              |
| ❌     | ~~x8ro.cc~~                                                         | ❓   |              |
| 🟢     | xabber.com                                                          | 🇬🇧   | ✅           |
| 🟢     | xabber.de                                                           | 🇩🇪   | ✅           |
| 🟢     | xabber.org                                                          | 🇬🇧   | 🔒           |
| 🟢     | xabber.ru                                                           | 🇬🇧   | 🔒           |
| 🟢     | xapek.org                                                           | 🇩🇪   | 🔒           |
| 🟢     | xbot.at                                                             | 🇦🇹   | 🔒           |
| 🔴     | xdfr.de                                                             | 🇩🇪   |              |
| 🟢     | xenoworld.de                                                        | 🇩🇪   | 🔒           |
| 🔴     | xgenplus.com                                                        | 🇮🇳   |              |
| ❌     | ~~xhec.one~~                                                        | ❓   |              |
| 🔴     | xiaoyu.net                                                          | 🇯🇵   |              |
| 🟢     | xjabber.org                                                         | 🇺🇦   | 🔒           |
| 🔴     | xkst.de                                                             | 🇩🇪   |              |
| 🔴     | xm88.me                                                             | 🇨🇦   |              |
| 🟡     | xmakina.org                                                         | 🇺🇸   |              |
| 🟢     | xmamsg.ukwest.cloudapp.azure.com                                    | 🇬🇧   | 🔒           |
| 🟢     | xmmg.ru                                                             | 🇩🇪   | ✅           |
| 🟢     | xmp.pm                                                              | 🇨🇦   | ✅           |
| ❌     | ~~xmpme.xyz~~                                                       | ❓   |              |
| 🟡     | xmpp-hosting.conversations.im                                       | 🇩🇪   |              |
| 🟢     | xmpp-hosting.de                                                     | 🇩🇪   | ✅           |
| 🟢     | xmpp-lev.nsupdate.info                                              | 🇩🇪   | 🔒           |
| ❌     | ~~xmpp-qa1.tk~~                                                     | ❓   |              |
| 🟢     | xmpp-stg.event.gd                                                   | 🇩🇪   | 🔒           |
| 🟡     | xmpp-test.kim.uni-konstanz.de                                       | 🇩🇪   |              |
| 🟢     | xmpp.076.ne.jp                                                      | 🇯🇵   | 🔒           |
| 🟡     | xmpp.adiumentum.com                                                 | 🇩🇪   |              |
| 🟢     | xmpp.airvpn.org                                                     | 🇮🇪   | 🔒           |
| 🟢     | xmpp.anjara.org                                                     | 🇮🇹   | ✅           |
| 🟡     | xmpp.ant.gliwice.pl                                                 | 🇵🇱   |              |
| ❌     | ~~xmpp.apan.org~~                                                   | ❓   |              |
| ❌     | ~~xmpp.automat.one~~                                                | ❓   |              |
| 🔴     | xmpp.automat.run                                                    | 🇩🇪   |              |
| 🔴     | xmpp.azurs.fr                                                       | ❓   |              |
| 🟢     | xmpp.bj                                                             | 🇸🇪   | ✅           |
| 🟢     | xmpp.bm79.de                                                        | 🇩🇪   | ✅           |
| 🔴     | xmpp.brax.live                                                      | 🇺🇸   |              |
| 🟢     | xmpp.breezeproduction.se                                            | 🇮🇪   | ✅           |
| 🔴     | xmpp.bubbletea.dev                                                  | 🇺🇸   |              |
| 🟢     | xmpp.bwinf.de                                                       | 🇩🇪   | 🔒           |
| 🔴     | xmpp.by                                                             | 🇧🇾   |              |
| 🟢     | xmpp.cc                                                             | 🇺🇸   | ✅           |
| ❌     | ~~xmpp.centurion-consulting.tech~~                                  | ❓   |              |
| ❌     | ~~xmpp.centurion-it.site~~                                          | ❓   |              |
| 🟢     | xmpp.chaosfield.at                                                  | 🇩🇪   | ✅           |
| 🟢     | xmpp.chat-secure.de                                                 | 🇩🇪   | ✅           |
| 🟡     | xmpp.chinwag.im                                                     | 🇦🇺   |              |
| 🟢     | xmpp.clearview-intelligence.io                                      | 🇮🇪   | ✅           |
| 🟢     | xmpp.cloud                                                          | 🇺🇸   | ✅           |
| 🟢     | xmpp.cn                                                             | 🇳🇱   | ✅           |
| 🟢     | xmpp.co                                                             | 🇺🇸   | ✅           |
| 🟡     | xmpp.cock.li                                                        | 🇷🇸   |              |
| 🟡     | xmpp.codeblau.de                                                    | 🇩🇪   |              |
| 🟢     | xmpp.coldfeet.de                                                    | 🇩🇪   | 🔒           |
| 🟢     | xmpp.cx                                                             | 🇺🇸   | ✅           |
| 🟢     | xmpp.cz                                                             | 🇨🇿   | 🔒           |
| 🟢     | xmpp.de                                                             | 🇫🇷   | ✅           |
| 🟢     | xmpp.dipulse.it                                                     | 🇩🇪   | ✅           |
| 🟡     | xmpp.dismail.de                                                     | 🇩🇪   |              |
| 🔴     | xmpp.dizerens.net                                                   | 🇨🇭   |              |
| 🟢     | xmpp.dj                                                             | 🇸🇪   | ✅           |
| 🔴     | xmpp.dk                                                             | 🇩🇪   |              |
| 🟢     | xmpp.dnevnik.ru                                                     | 🇷🇺   | 🔒           |
| ❌     | ~~xmpp.donjuan.lecturify.net~~                                      | ❓   |              |
| ❌     | ~~xmpp.dotbitcoin.io~~                                              | ❓   |              |
| 🟢     | xmpp.drewes-solar.de                                                | 🇩🇪   | 🔒           |
| 🟡     | xmpp.dwservice.net                                                  | 🇩🇪   |              |
| 🟢     | xmpp.earth                                                          | 🇩🇪   | ✅           |
| 🟢     | xmpp.ebertus.org                                                    | 🇩🇪   | ✅           |
| ❌     | ~~xmpp.eco.br~~                                                     | ❓   |              |
| 🟡     | xmpp.ejik.org                                                       | 🇷🇺   |              |
| 🟢     | xmpp.emmaliddell.com                                                | 🇩🇪   | ✅           |
| 🟢     | xmpp.fi                                                             | 🇺🇸   | ✅           |
| 🟢     | xmpp.fidion.de                                                      | 🇩🇪   | 🔒           |
| 🔴     | xmpp.fishbowler.net                                                 | ❓   |              |
| 🔴     | xmpp.flachgau-it.at                                                 | 🇦🇹   |              |
| ❌     | ~~xmpp.foucry.net~~                                                 | ❓   |              |
| 🟢     | xmpp.fun                                                            | 🇺🇸   | ✅           |
| 🔴     | xmpp.futuregadget.team                                              | 🇷🇺   |              |
| ❌     | ~~xmpp.fyber.space~~                                                | ❓   |              |
| 🔴     | xmpp.getsmartdev.ca                                                 | 🇨🇦   |              |
| 🟢     | xmpp.gg                                                             | 🇳🇱   | ✅           |
| 🟡     | xmpp.globalsib.net                                                  | 🇩🇪   |              |
| 🔴     | xmpp.goabode.com                                                    | 🇺🇸   |              |
| 🟢     | xmpp.gpcf.eu                                                        | 🇩🇪   | 🔒           |
| 🟡     | xmpp.gr4v.net                                                       | 🇩🇪   |              |
| 🟡     | xmpp.hboehnke.de                                                    | 🇩🇪   |              |
| 🟡     | xmpp.heapsort.de                                                    | 🇩🇪   |              |
| 🟢     | xmpp.helge-brunkhorst.de                                            | 🇩🇪   | 🔒           |
| 🟡     | xmpp.high-way.me                                                    | 🇳🇱   |              |
| 🔴     | xmpp.hk                                                             | 🇯🇵   |              |
| ❌     | ~~xmpp.hks-projekt.at~~                                             | ❓   |              |
| ❌     | ~~xmpp.i-dra-durch.de~~                                             | ❓   |              |
| 🟢     | xmpp.icloseli.com                                                   | 🇺🇸   | ✅           |
| 🟡     | xmpp.idlerelaychat.de                                               | 🇩🇪   |              |
| 🟢     | xmpp.igniterealtime.org                                             | 🇩🇪   | 🔒           |
| 🟢     | xmpp.in.ua                                                          | 🇺🇦   | ✅           |
| ❌     | ~~xmpp.international~~                                              | ❓   |              |
| 🟢     | xmpp.is                                                             | 🇺🇸   | ✅           |
| 🟢     | xmpp.ison.ws                                                        | 🇩🇪   | 🔒           |
| 🟢     | xmpp.it                                                             | 🇸🇪   | ✅           |
| ❌     | ~~xmpp.jabber.ovh~~                                                 | ❓   |              |
| 🟢     | xmpp.jabbernaut.de                                                  | 🇩🇪   | 🔒           |
| 🟡     | xmpp.jabberworld.info                                               | 🇳🇱   |              |
| 🟡     | xmpp.jix.im                                                         | 🇬🇧   |              |
| 🟢     | xmpp.jp                                                             | 🇯🇵   | ✅           |
| ❌     | ~~xmpp.kaiseapp.in~~                                                | ❓   |              |
| ❌     | ~~xmpp.kemonine.info~~                                              | ❓   |              |
| 🔴     | xmpp.kwoh.de                                                        | 🇩🇪   |              |
| 🟢     | xmpp.la                                                             | 🇳🇱   | ✅           |
| ❌     | ~~xmpp.labrilliantglobal.com~~                                      | ❓   |              |
| ❌     | ~~xmpp.libretank.org~~                                              | ❓   |              |
| 🔴     | xmpp.linksyssmartwifi.com                                           | 🇺🇸   |              |
| ❌     | ~~xmpp.linuxkompis.se~~                                             | ❓   |              |
| 🟡     | xmpp.lordvan.com                                                    | 🇦🇹   |              |
| 🟢     | xmpp.lt                                                             | 🇳🇱   | ✅           |
| 🔴     | xmpp.lu                                                             | 🇱🇺   |              |
| ❌     | ~~xmpp.luebke4you.de~~                                              | ❓   |              |
| 🔴     | xmpp.lundgrensjostrom.com                                           | 🇫🇮   |              |
| 🟡     | xmpp.mailbox.org                                                    | 🇩🇪   |              |
| 🟡     | xmpp.mainframe.io                                                   | 🇩🇪   |              |
| 🟢     | xmpp.markusweimar.de                                                | 🇺🇸   | ✅           |
| ❌     | ~~xmpp.mattiaturin.duckdns.org~~                                    | ❓   |              |
| 🟢     | xmpp.medusa.priv.at                                                 | 🇫🇮   | 🔒           |
| 🔴     | xmpp.meejah.ca                                                      | 🇺🇸   |              |
| 🟢     | xmpp.mmnx.de                                                        | 🇩🇪   | 🔒           |
| 🟢     | xmpp.mrsool.co                                                      | 🇫🇷   | ✅           |
| 🟢     | xmpp.mundoopensource.com.br                                         | 🇬🇧   | 🔒           |
| 🟢     | xmpp.myesmart.net                                                   | 🇮🇪   | ✅           |
| ❌     | ~~xmpp.nap.rocks~~                                                  | ❓   |              |
| 🔴     | xmpp.nbi.dk                                                         | 🇩🇰   |              |
| 🟢     | xmpp.nck1236.com                                                    | 🇺🇸   | 🔒           |
| 🟢     | xmpp.net.br                                                         | 🇳🇱   | ✅           |
| 🔴     | xmpp.net4sec.com                                                    | 🇩🇪   |              |
| 🟢     | xmpp.nijika.org                                                     | 🇺🇸   | ✅           |
| 🟡     | xmpp.nixnet.services                                                | 🇩🇪   |              |
| 🟡     | xmpp.nlnet.nl                                                       | 🇳🇱   |              |
| 🟡     | xmpp.nuage.me                                                       | 🇩🇪   |              |
| 🟢     | xmpp.odin.ws                                                        | 🇦🇹   | ✅           |
| ❌     | ~~xmpp.org.es~~                                                     | ❓   |              |
| 🟢     | xmpp.org.uk                                                         | 🇫🇮   | 🔒           |
| 🟢     | xmpp.party                                                          | 🇺🇸   | ✅           |
| 🟡     | xmpp.pimux.de                                                       | 🇩🇪   |              |
| 🔴     | xmpp.pingu.at                                                       | 🇦🇹   |              |
| 🟢     | xmpp.pixelpaper.org                                                 | 🇩🇪   | 🔒           |
| 🔴     | xmpp.privacypolicy.fyi                                              | 🇺🇸   |              |
| 🔴     | xmpp.private-messaging.de                                           | 🇩🇪   |              |
| 🟡     | xmpp.proxience.net                                                  | 🇫🇷   |              |
| 🟡     | xmpp.prozserin.org                                                  | 🇩🇪   |              |
| ❌     | ~~xmpp.pw~~                                                         | ❓   |              |
| 🟢     | xmpp.quakestyle.com                                                 | 🇵🇱   | 🔒           |
| 🟢     | xmpp.re                                                             | 🇸🇪   | ✅           |
| 🔴     | xmpp.redhelper.ru                                                   | 🇷🇺   |              |
| ❌     | ~~xmpp.rickscoff.ovh~~                                              | ❓   |              |
| 🟢     | xmpp.rmpn.de                                                        | 🇩🇪   | 🔒           |
| 🟢     | xmpp.rochefort.de                                                   | 🇩🇪   | ✅           |
| 🟢     | xmpp.ru                                                             | 🇩🇪   | ✅           |
| 🔴     | xmpp.rz.wg1337.de                                                   | 🇩🇪   |              |
| 🟡     | xmpp.sapib.ca                                                       | 🇨🇦   |              |
| 🟢     | xmpp.saveality.net                                                  | 🇩🇪   | ✅           |
| 🟢     | xmpp.sg                                                             | 🇸🇪   | ✅           |
| 🟢     | xmpp.si                                                             | 🇺🇸   | ✅           |
| 🟢     | xmpp.sinelabs.ca                                                    | 🇮🇸   | ✅           |
| 🟢     | xmpp.someodd.zip                                                    | 🇺🇸   | 🔒           |
| 🟡     | xmpp.srv.rep.pm                                                     | 🇩🇪   |              |
| 🟡     | xmpp.steinmann.cx                                                   | 🇫🇮   |              |
| 🟢     | xmpp.su                                                             | 🇳🇱   | ✅           |
| 🟡     | xmpp.suchat.org                                                     | 🇫🇮   |              |
| 🔴     | xmpp.suitabletech.com                                               | 🇺🇸   |              |
| 🟢     | xmpp.sumit.im                                                       | 🇩🇪   | 🔒           |
| ❌     | ~~xmpp.swsp.eu~~                                                    | ❓   |              |
| 🟢     | xmpp.sys-eng.de                                                     | 🇩🇪   | 🔒           |
| 🟡     | xmpp.sysmaster.com                                                  | 🇧🇬   |              |
| 🔴     | xmpp.talkhomeapp.com                                                | 🇬🇧   |              |
| 🔴     | xmpp.talkhomeapps.com                                               | 🇬🇧   |              |
| 🟡     | xmpp.tecnobrain.com                                                 | 🇩🇪   |              |
| 🟢     | xmpp.tel                                                            | 🇮🇸   | ✅           |
| 🔴     | xmpp.tez-tour.com                                                   | 🇷🇺   |              |
| 🔴     | xmpp.to                                                             | 🇺🇸   |              |
| 🟡     | xmpp.toastal.in.th                                                  | 🇹🇭   |              |
| 🟢     | xmpp.toucht.one                                                     | 🇺🇸   | ✅           |
| 🟡     | xmpp.trashserver.net                                                | 🇩🇪   |              |
| 🟢     | xmpp.tspi.at                                                        | 🇩🇪   | 🔒           |
| 🟢     | xmpp.tw                                                             | 🇸🇪   | ✅           |
| ❌     | ~~xmpp.uhc.onl~~                                                    | ❓   |              |
| 🟡     | xmpp.uni-konstanz.de                                                | 🇩🇪   |              |
| 🔴     | xmpp.universaltonemgmt.com                                          | 🇺🇸   |              |
| 🟢     | xmpp.urkob.com                                                      | 🇫🇷   | ✅           |
| 🟢     | xmpp.urspringer.de                                                  | 🇩🇪   | 🔒           |
| 🟡     | xmpp.uuxo.net                                                       | 🇩🇪   |              |
| ❌     | ~~xmpp.uwpx.org~~                                                   | ❓   |              |
| 🟢     | xmpp.van-elstraete.net                                              | 🇫🇷   | 🔒           |
| 🔴     | xmpp.verbyte.com                                                    | 🇨🇦   |              |
| 🟢     | xmpp.vn                                                             | 🇳🇱   | ✅           |
| ❌     | ~~xmpp.vpnina.ru~~                                                  | ❓   |              |
| 🟢     | xmpp.wajer.org                                                      | 🇳🇱   | 🔒           |
| 🟢     | xmpp.way2cloud.gocurb.com                                           | 🇺🇸   | ✅           |
| 🟡     | xmpp.whiteout.link                                                  | 🇫🇮   |              |
| 🔴     | xmpp.wienand-consulting.de                                          | 🇩🇪   |              |
| 🟢     | xmpp.wirefull.org                                                   | 🇫🇷   | 🔒           |
| 🟢     | xmpp.xyz                                                            | 🇺🇸   | ✅           |
| ❌     | ~~xmpp.zone~~                                                       | ❓   |              |
| 🟢     | xmpp01.daniels.haus                                                 | 🇫🇷   | ✅           |
| ❌     | ~~xmppcal.de~~                                                      | ❓   |              |
| 🟢     | xmppcc.m.in-app.io                                                  | 🇺🇸   | 🔒           |
| 🟢     | xmppdev01.xabber.com                                                | 🇬🇧   | ✅           |
| ❌     | ~~xmpprene.xyz~~                                                    | ❓   |              |
| 🟢     | xmpps.de                                                            | 🇩🇪   | 🔒           |
| 🟢     | xmppservice.de                                                      | 🇩🇪   | 🔒           |
| 🟢     | xmppx.io                                                            | 🇫🇷   | ✅           |
| 🟢     | xmppx.ru                                                            | 🇫🇷   | ✅           |
| ❌     | ~~xmsz.pl~~                                                         | ❓   |              |
| ❌     | ~~xmsz.space~~                                                      | ❓   |              |
| ❌     | ~~xoraxiom.com~~                                                    | ❓   |              |
| 🔴     | xslinc.com                                                          | 🇷🇺   |              |
| 🔴     | xxooxx.xyz                                                          | 🇺🇸   |              |
| 🟢     | xyis.info                                                           | 🇳🇱   | ✅           |
| 🟢     | xyzz.work                                                           | 🇺🇸   | ✅           |
| 🔴     | yaburov.com                                                         | 🇳🇱   |              |
| 🟢     | yakshed.org                                                         | 🇩🇪   | ✅           |
| 🟢     | yath.de                                                             | 🇩🇪   | 🔒           |
| 🟢     | yax.im                                                              | 🇩🇪   | ✅           |
| 🟢     | ybgood.de                                                           | 🇩🇪   | ✅           |
| 🟢     | yggdrasil.link                                                      | 🇸🇰   | ✅           |
| 🟢     | yhargla.org                                                         | 🇫🇷   | 🔒           |
| 🔴     | yo.lk                                                               | 🇩🇪   |              |
| 🔴     | yochat.eu                                                           | 🇩🇪   |              |
| 🔴     | youdabomb.social                                                    | 🇫🇷   |              |
| 🟢     | yourdata.forsale                                                    | 🇩🇪   | ✅           |
| 🟢     | yukari.puck.moe                                                     | 🇩🇪   | ✅           |
| 🟢     | z-i-m-a.de                                                          | 🇩🇪   | ✅           |
| ❌     | ~~z.nom.pl~~                                                        | ❓   |              |
| 🔴     | z0ne.chat                                                           | 🇩🇪   |              |
| ❌     | ~~z0ne.im~~                                                         | ❓   |              |
| 🟢     | zancanaro.id.au                                                     | 🇦🇺   | 🔒           |
| 🟢     | zapb.de                                                             | 🇩🇪   | ✅           |
| 🟢     | zashm.org                                                           | 🇺🇦   | ✅           |
| 🟢     | zauber.dynv6.net                                                    | 🇩🇪   | ✅           |
| ❌     | ~~zecircle.xyz~~                                                    | ❓   |              |
| 🔴     | zeit.brain-it.us                                                    | 🇺🇸   |              |
| 🟢     | zemarmot.net                                                        | 🇫🇷   | 🔒           |
| 🔴     | zhaba.space                                                         | 🇷🇺   |              |
| 🟢     | zijndomein.nl                                                       | 🇳🇱   | ✅           |
| 🔴     | zinthos.dev                                                         | 🇺🇸   |              |
| 🔴     | zircon.org.uk                                                       | 🇬🇧   |              |
| 🟢     | zknt.org                                                            | 🇩🇪   | 🔒           |
| 🟢     | zloy.im                                                             | 🇳🇱   | ✅           |
| 🟢     | znik.co.uk                                                          | 🇳🇱   | 🔒           |
| 🟢     | znik.sk                                                             | 🇳🇱   | 🔒           |
| 🟢     | zom.bi                                                              | 🇩🇪   | 🔒           |
| 🔴     | zoomiti.net                                                         | 🇺🇸   |              |
| 🟢     | zorro.casa                                                          | 🇺🇸   | ✅           |
| 🟡     | zp1.net                                                             | 🇫🇷   |              |
| ❌     | ~~zpeterg.com~~                                                     | ❓   |              |
| 🔴     | zsim.de                                                             | 🇺🇸   |              |
| 🟢     | zsze.de                                                             | 🇩🇪   | 🔒           |
| 🟡     | zucker.schokokeks.org                                               | 🇩🇪   |              |
| 🟢     | zwohundertvier.de                                                   | 🇩🇪   | ✅           |


## Contributors

<a href="https://github.com/cyberanchor/xmppDB/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=cyberanchor/xmppDB" />
</a>

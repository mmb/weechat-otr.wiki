weechat-otr 1.3.0

| Client | Protocol | Issues |
| --- | --- | --- |
| [ChatSecure](https://chatsecure.org/) on iOS | Jabber using Bitlbee | none |
| [ChatSecure](https://guardianproject.info/apps/chatsecure/) (13.0.6 on [Android](https://play.google.com/store/apps/details?id=info.guardianproject.otr.app.im)) | Jabber using Bitlbee | /otr start in weechat-otr seems to work but messages sent result in "received an unreadable encrypted message" in ChatSecure, ChatSecure never switches to encrypted mode. Starting the session in ChatSecure results in a few messages exchanged, but neither ChatSecure nor weechat-otr switch to encrypted mode. Problems can be reproduced using Gajim. See [#38](https://github.com/mmb/weechat-otr/issues/38) |
| [Gajim](https://gajim.org/) (0.15.4-1 from [saucy](http://packages.ubuntu.com/saucy/gajim)) | Jabber using Bitlbee | none |
| [Kopete](http://kde.org/applications/internet/kopete/) (4.8.2-0ubuntu1 from [precise](http://packages.ubuntu.com/precise/kopete)) | Jabber using Bitlbee | none |
| [mcabber]() (0.10.2-1 from [saucy](http://packages.ubuntu.com/saucy/mcabber)) | Jabber using Bitlbee | none |
| [Pidgin](https://pidgin.im/) (pidgin-otr 4.0.0-1 from [saucy](http://packages.ubuntu.com/saucy/pidgin-otr)) | IRC | Query message is partially shown, see [#28](https://github.com/mmb/weechat-otr/issues/28) |
| [Pidgin](https://pidgin.im/) (pidgin-otr 4.0.0-1 from [saucy](http://packages.ubuntu.com/saucy/pidgin-otr)) | Jabber using Bitlbee | Query message is partially shown, see [#28](https://github.com/mmb/weechat-otr/issues/28) |
| [Xabber](http://www.xabber.org/) (0.9.30b on [Android](https://play.google.com/store/apps/details?id=com.xabber.android)) | Jabber using Bitlbee | Similar to ChatSecure/Android except that when Xabber starts a session, an OTR message (such as "?OTR:AAAK[...]w==.") is displayed as normal message in weechat-otr. Xabber *works* with Gajim. See [#38](https://github.com/mmb/weechat-otr/issues/38) |
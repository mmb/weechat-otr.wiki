* [OTR session using bitlbee fails to start](#OTR session using bitlbee fails to start)

# OTR session using bitlbee fails to start

bitlbee can have its own OTR implementation. When bitlbee OTR is set to `opportunistic` it can intercept OTR messages before they get to weechat-otr and interfere with session establishment. To disable bitlbee OTR type `set otr_policy never` in the bitlbee buffer. See http://wiki.bitlbee.org/bitlbee-otr
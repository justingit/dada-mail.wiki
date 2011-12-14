=head2 Dada Mail Wishlist!

Please add your own Wishes. 

=head2 Dada Bridge

=head3 Rejecting Messages based on the Date: header

It may be useful to reject messages that Dada Bridge sees as too, "old", by simply reading out the Date: header and comparing it what the date is now. Sometimes, if there's problems with some part of Dada Bridge, messages queue up (perhaps for days) and once everything is cleared, you then get awash with outdated messages that go to the list all of a sudden. 

=head3 Moderation of non-subscribed addresses 

L<http://dadamailproject.com/support/boards/viewtopic.php?t=2751&p=10714#p10714>

I<I've used Mailman in the past, and it's behavior is that is sends a moderation request, which has the possibility to add the e-mail address to the Authorized Senders list, or to just pass it along. And off course to reject the message.>

I<I'm using Dada mail for a small private subscription list. The logic behind this is that sometimes when a subscribed user sends or replies to a message on this list, they sometimes select (willingly or by accident) another account in their e-mailclient.>

I<Perhaps this can be feature request? So that there's an option to allow messages from unsubscribed email-addresses to go to the moderator queue?>

=head2 Sender Header

=head3 Adding the Sender header to emails

L<http://dadamailproject.com/support/boards/viewtopic.php?f=7&t=2770>

I'd love for Dada Mail to (optionally) add a Sender header to outbound mail, as some other mailing list apps already do. It particularly makes sense for discussion lists, where the From header is always that of the person sending the email through the list, and therefore the From header varies from email to email (and might not always be recognised by the recipients in a large mailing list). The Sender header then can be set to the identity of the mailing list itself, which then provides a quick and easy way for the recipeints to see that the email came from that list, particularly when they don't recognise the name in the From header. However even for announce-only lists, the Sender header might be useful in some cases.

Some mail clients will even display the Sender header by showing that the email came from "Mailing List Name on behalf of John Smith", which can be particularly helpful.

The Sender header should be customisable on a list-by-list basis. Both the "name" part and the "email" part of the Sender header should be customisable. Some list owners might want to set the Sender header to that of the list owner's address (bounce address), while other owners might want to set the Sender header to the discussion list (Dada Bridge) address. Yet other owners might not want/need the Sender header at all, so it should be disabled by default and only available for those who want it.

Other benefits include making it easier for the recipients to filter the emails (they can filter on the Sender header), and making it easier for the recipients to whitelist the emails (by adding the list's address, which is contained in the Sender header, to their whitelist or their address book). The Sender header is also used by some mail authentication schemes, such as Sender-ID and DomainKeys, for authentication of mail sent from a mailing list.

For further information on why I think the Sender header is a good idea, please check out the discussion at the above URL.

=head2 Amazon SES

The error messages about blacklisted email addresses, going over a sending quota are pretty easy to grok and it would be nice if there was more close integration with Dada Mail and SES for these. for example, if Amazon SES comes back that you're over your sending quota for the day, well, stop sending messages! :) 

=head2 Beatitude: Test Messages to Everyone (not just List Owners) 

For some reason, the only option to send a test message to, is the list owner. That should be opened up to allow you to send a test message to anybody. 

Some records in the dada_subscribers table display sub_confirm_list as the list type.

The profiles table has email addresses corresponding to the sub_confirm_list records such that if the record is on the sub_confirm_list the email address in the profiles table is preceded with an asterisk.

As far as I can figure out, those asterisks indicate a subscriber who has completed the registration form, but has not yet replied to the confirmatory email.

I figure there are 3 types of uncompleted registration:

Type 1 is the potential subscriber who didn't understand my onscreen instructions and never bothered to check in the junk mail folder for the confirmatory email ... and wandered away.

Type 2 is the existing subscriber who, for whatever reason, possibly trying to effect a change of address or something, tried to sign up a second time and got a message saying, in effect. "Why are you doing this? You're already signed up!"

Type 3 is the troublemaker who attempted to effect a bogus registration, but was unable to do so because he/she wasn't in control of the Inbox to which the confirmatory email was sent and, therefore, could not complete the registration.

So far so good.

I recognize that no harm is being done by these sorts of entries being in the database, but I like to run a clean ship and wouldn't mind seeing a button that would give the administrator the option of deleting such entries from both tables.

It could be that, from a developer's point of view, holding on to these items is a feature. From an administrator's point of view, after a week or so has gone by without the registration being completed such entries are just clutter.
 
Do you think a delete mechanism could be added in some future version of the program?
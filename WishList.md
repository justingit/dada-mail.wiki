Release 11.7  related 

Modify 2 items to allow the database to control the format or syntax that is in the Bridge screen called
From : Header Pharse   and modify code in DADA/App/FormatMessages.pm  line 1619 

1.  allow the From:Header Pharse be visable and modify whether it is Announcement or Discussion list.

2   replace code in Formatemessages.pm line 1619 with code from 1556  so this value is always obtained 
     from the database 

This way the database controls the values rather than having to change any code in the software.

Program         DADA/App/FormatMessages.pm
line 1556    my $d          = $self->{ls}->param('group_list_pp_mode_from_phrase');
line 1619    my $d          = '<!-- tmpl_var list_settings.list_name --> [<!-- tmpl_var original_from_phrase default="" --> <!-- tmpl_var subscriber.email -->]';
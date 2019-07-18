Call system command
`Call System using $cmd_string #status`


http://www.psoftsearch.com/calling-unix-scripts-from-sqr/


PeopleCode to Convert Date to String

`local Date &partyLikeIts = DateValue("31/12/1999"); /* proper dd/mm/yyyy format : ) */
local String &s = DateTimeToLocalizedString(&partyLikeIts, "d/M/y");`

https://thepeoplesoftexperience.wordpress.com/2016/02/05/peoplecode-to-convert-date-to-string/
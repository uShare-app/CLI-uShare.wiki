# _**Search File**_
###Information
This command allows you to search a file
###Usage
Use `ushare search` <br>
You can add two argument :<br>
 `-p` : For change the page, if more than 200 result<br>
 `-d` : Fro search a file with a date (aaaa-mm-dd)<br>
###Example
`ushare search` : Search all the file<br>
`ushare search -d 2016-10-12` : Search all the file who have been uploaded in the October 10th 2016
`ushare search -d 2016-10-12 -p 2` : Show  the second page of the file who have been uploaded in the October 10th 2016<br>
###Return
Returns a table with all the information of the desired files<br>
`ShortName` : The short name<br>
`OriginalFileName` : The real file name of the file<br>
`Size` : Size of the file (bytes)<br>
`Encoding` : The Encoding of the file<br>
`MimeType` : The mime type of the file<br>
`Extension` : Extension of the file<br>
`Senderid` : The senderid<br>
`Views` : The number of the views of the file<br>
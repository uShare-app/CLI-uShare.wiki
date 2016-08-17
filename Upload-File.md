# _**Upload File**_
###Information
ROUTE : `/file/upload`<br>
This command allow you to upload a file (img, zip or all of what you want share) easily and fast<br>
This command return a link with the URL of your uploaded file<
###Usage
Use `ushare <file>` OR `ushare upload <file>`<br>
You can add one argument `-c` for copy the link in the copyboard
###Examples
`ushare log.txt` : Upload the file `log.txt` on the server<br>
`ushare /home/someuser/Pictures/hello.png -c` : Upload the file `hello.png` on the server and copy the link of the URL in your clipboard<br>
`ushare ./../Download/someFile.zip` : Upload the file `someFile.zip` on the server
###Return
Return the url of the file
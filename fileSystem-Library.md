_This is the library used by the cloud, which is contained in the file [fileSystem.php](https://github.com/ArnyminerZ/CNCPi/blob/master/Web/fileSystem.php)._
# FileSystem Library
Specify method with `?o=[method]`
## MKDIR
This is for creating a directory <br />
You have to specify the parameter _d_, for the name of the directory to create.<br />
ex: `/fileSystem.php?o=MKDIR&d=My+Great+Folder`
## RMDIR
This is for removing a directory <br />
You have to specify the parameter _d_, for the name of the directory to remove.<br />
ex: `/fileSystem.php?o=RMDIR&d=My+Old+Folder`
## RNDIR
This is for renaming a directory <br />
You have to specify the parameter _d_, for the name of the old directory name.<br />
And the parameter _n_, for the new name.<br />
ex: `/fileSystem.php?o=RN&d=My+Old+Named+Folder&n=My+Brand+New+Folder`
## RM
This is for removing a file <br />
You have to specify the parameter _f_, for the name of the file to remove.<br />
ex: `/fileSystem.php?o=RM&d=My+Old+File`
## RN
This is for renaming a file <br />
You have to specify the parameter _f_, for the name of the old file name.<br />
And the parameter _n_, for the new name.<br />
ex: `/fileSystem.php?o=RN&d=My+Old+Named+File&n=My+Brand+New+File`
## COMPRESS
This is for compressing and downloading a file or folder <br />
You have to specify the parameter _c_, for the name of the file or directory to compress.<br />
And the parameter _r_, for the name of the compressed file (**add at the end _.zip_**).<br />
ex: `/fileSystem.php?o=COMPRESS&c=Downloadable+Folder&r=Compressed+Folder.zip`
## UPL_FILE
This is for uploading files
You need to redirect from a form with a file picker with name _fileToUpload_, this form need to have the method _post_, and the action url must be set to _fileSystem.php?o=UPL_FILE_.
form ex: `<form method="post" action="fileSystem.php?o=UPL_FILE"><input type="file" name="fileToUpload" /><button type="submit">Upload</button</form>`

***

## tab
This is an optional parameter, if you specify this, _$_SESSION["tab"]_ will be set to the number you specify. This is used by the main web page, for selecting a specific tab page.<br />
ex: `&tab=1`
## returnTo
This is an optional parameter, if you specify this, after doing the operation specified, you will be redirected to the specified page.<br />
ex: `&returnTo=index.php`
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
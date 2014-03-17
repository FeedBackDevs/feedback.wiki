#### Windows users:

Currently only tested using Visual Studio.

##### Prerequisites:
* Visual Studio (preferred version)
* [DirectX SDK](http://www.microsoft.com/en-us/download/details.aspx?id=6812) - Only required if using VS2010 or earlier; the recent Windows SDKs include DirectX
* [DMD](http://dlang.org/download.html) with VisualD -  Make sure to use the windows installer; it will detect your VS installation paths

If you use VS2010 or earlier, you'll need to add the DirectX SDK lib path to your sc.ini file.  
Open [D install path]\dmd2\windows\bin\sc.ini in a text editor, and add the following lines to the bottom of the file:
```
; DirectX libraries
LIB=%LIB%;"C:\Program Files (x86)\Microsoft DirectX SDK (June 2010)\Lib\x64"
```
Note: Confirm that your DXSDK path is correct.

I use VS2010, which seems to work fine. I have also tested VS2012 and VS2013, which both worked fine too.

##### Instructions:
* Clone fuji: `workspace\> git clone git@github.com:TurkeyMan/fuji.git`
* Clone feedback: `workspace\> git clone git@github.com:FeedBackDevs/feedback.git`
* Generate the project file by running `create_project.bat` in the feedback root
* [VS2012/VS2013 only]: The solution dependencies don't seem to be created properly; open the solution -> right click solution -> 'Project Dependencies...' -> configure FeedBack to depend on Fuji and FujiD.
It all worked flawlessly right? ;)
* Open the .sln, build... run.

Please report any issues encountered so we can resolve them, or update this guide.

#### Linux users:

##### Prerequisites:
* [DMD](http://dlang.org/download.html)
* Some libs... (todo: list to come)

##### Instructions:
* Clone fuji: `git clone git@github.com:TurkeyMan/fuji.git`
* Clone feedback: `git clone git@github.com:FeedBackDevs/feedback.git`
* Move to the feedback dir: `cd feedback`
* Generate the makefile: `./create_project.sh`, select 'GNU Makefile'
* `make` and run `./FeedBack_Debug`

I'll bet that didn't work... please let me know what went wrong? :)

![Analytics](https://ga-beacon.appspot.com/UA-46856606-1/feedback/wiki?pixel)
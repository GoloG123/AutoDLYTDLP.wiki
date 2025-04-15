### Welcome to the official wiki for _YouTube Channel Downloader_, a simple and personal tool designed to automatically download videos from YouTube channels at regular intervals.

This application features a user-friendly interface built on top of the powerful [YT-DLP](https://github.com/yt-dlp/yt-dlp) backend. It was initially created for personal use, but I’ve decided to make it available here on GitHub — just in case it might help or bring joy to others! 
***

##  * 🌱 About the Project :
* I’m not a professional developer — I built this project for fun and out of personal interest. I enjoy learning and experimenting, and this app is one of the results. While the core functionality works, many features are still missing or under development.

* The application is currently available only in **French**, and it's still in its early stages. Expect bugs, limitations, and improvements to come.
***
## ✅ Current Features
* Add YouTube channels or individual video links to a download list

* Choose output format: Video and Audio in `.mp4` or `.webm`

* Set the number of latest videos to download

* Automatic check to skip already downloaded videos

* Quick Download button for instantly downloading a single video or channel with a default folder

* Periodic download interval (every X seconds/minutes/hours)

* Save and manage a list of your subscriptions

* Automatically launch at Windows startup and will minimize to the system tray for background operation.

* Can check and update YT-DLP.exe

## 🚧 Upcoming Features
Here are some features that will be added in future updates:

* Language selection for video downloads:
 _Currently, videos are downloaded with French audio when available (as that's my personal preference)._
_In the future, you’ll be able to choose your preferred language for videos that support multi-language audio tracks_.

* Sorting options for the subscription list

* Editing channels in the list after they’ve been added

* Improved UI translations and a proper language selector for the entire app interface

* Currently, the database file (data.txt) and the configuration file (config.ini) are stored in the user's home directory:
`C:\Users\YourName\data.txt`
`C:\Users\YourName\config.ini` This will soon change — both files will be moved to a dedicated folder:
`C:\Users\YourName\AppData\Roaming\AutoDL`


***


Let me know if you’d like to see other features added in the future — feel free to share your suggestions!

**Feel free to explore, contribute, or just use the tool as it is. Thanks for stopping by!**